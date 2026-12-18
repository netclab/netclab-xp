# An AI agent under a policy

An AI agent changes the VPN the way an engineer does: a field of the Connection, not a
command on the router. The agent's guardrail is a policy, written by the engineer, that says
which fields the agent may change and how far: here the tunnels' MSS, not below 1300, and
never the AWS gateway. One policy covers the router and AWS, and the status shows whether
the tunnels and BGP stayed up.

This page starts where the [quick start](index.md#quick-start) ends: the Connection
`edge1-aws` in `lab`, both tunnels ready.

## The agent

The agent reaches the cluster through
[kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server), an MCP server
for Kubernetes, nothing built for networks. The MCP server runs in `lab` with the identity
of the ServiceAccount `netops-agent`, and RBAC gives that account permission to read and
change Connections there, and to read the tunnel interfaces they make, nothing else. The
tunnel interfaces tell the agent whether the router has confirmed a change:

```yaml
rules:
- apiGroups: ["aws-vpn.netclab.dev"]
  resources: ["connections"]
  verbs: ["get", "list", "watch", "patch", "update"]
- apiGroups: ["iosxe.netclab.dev"]
  resources: ["tunnelinterfaces"]
  verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -k aws-vpn/scenarios/agent
kubectl -n lab rollout status deploy/netops-mcp
```

## Without a policy

RBAC permission alone lets the agent move the VPN to another gateway. `--as` sends the
change as the agent's account, and `--dry-run=server` lets the cluster judge it without
applying it:

```bash
kubectl -n lab patch connection edge1-aws --type=merge --dry-run=server \
  --as=system:serviceaccount:lab:netops-agent \
  -p '{"spec":{"targetGateway":{"vpnGatewayId":"vgw-0fedcba9876543210"}}}'
```

```console
connection.aws-vpn.netclab.dev/edge1-aws patched
```

## The policy

```bash
kubectl apply -k aws-vpn/scenarios/agent-policy
```

The policy, from `aws-vpn/scenarios/agent-policy/policy.yaml`. Each entry under
`validations` is one check, and its `message` is what the agent gets back when the check
fails:

```yaml
spec:
  matchConditions:
  - name: the-agent
    expression: request.userInfo.username == "system:serviceaccount:lab:netops-agent"
  validations:
  - expression: object.spec.targetGateway == oldObject.spec.targetGateway
    message: the agent may tune the tunnels, not change the AWS gateway
  - expression: object.spec.customerGateway.?tunnelInterfaceSpec.?tcpAdjustMss.orValue(1379) >= 1300
    message: the agent may not set the tunnels' MSS below 1300
```

The policy applies to the agent's account alone; an engineer's own changes pass as before.

## Through MCP

What an agent sends, sent by hand with
[MCP Inspector](https://github.com/modelcontextprotocol/inspector)'s CLI, which needs
Node.js 22.23.4, 24.22.1 or newer. Any MCP client works the same way, an AI agent included:
the client adds `http://localhost:18080/mcp` as a streamable HTTP server.

```bash
kubectl -n lab port-forward svc/netops-mcp 18080:8080 &
INSPECTOR="npx -y @modelcontextprotocol/inspector@2.20.0 --cli http://localhost:18080/mcp"
```

The MCP server's tool `resources_create_or_update` takes the whole Connection as the agent
wants it, not a diff. Below, `yq` builds that Connection from the package's example,
`aws-vpn/examples/connection/edge1.yaml`.

The MSS, to 1360:

```bash
$INSPECTOR --method tools/call --tool-name resources_create_or_update --tool-arg "resource=$(
  yq '.spec.customerGateway.tunnelInterfaceSpec.tcpAdjustMss = 1360' \
    aws-vpn/examples/connection/edge1.yaml)"
```

```console
{
  "content": [
    {
      "type": "text",
      "text": "# The following resources (YAML) have been created or updated successfully\n- apiVersion: aws-vpn.netclab.dev/v1alpha1\n  kind: Connection\n..."
    }
  ]
}
```

The MSS, to 1000:

```bash
$INSPECTOR --method tools/call --tool-name resources_create_or_update --tool-arg "resource=$(
  yq '.spec.customerGateway.tunnelInterfaceSpec.tcpAdjustMss = 1000' \
    aws-vpn/examples/connection/edge1.yaml)"
```

```console
{
  "content": [
    {
      "type": "text",
      "text": "failed to create or update resources: connections.aws-vpn.netclab.dev \"edge1-aws\" is forbidden: ValidatingAdmissionPolicy 'netops-agent' with binding 'netops-agent' denied request: the agent may not set the tunnels' MSS below 1300"
    }
  ],
  "structuredContent": {
    "code": 422,
    "reason": "Invalid"
  },
  "isError": true
}
{"error":{"code":"tool_is_error","message":"Tool 'resources_create_or_update' returned isError:true."}}
```

The gateway, in a Connection that keeps the MSS of 1360 from the first change:

```bash
$INSPECTOR --method tools/call --tool-name resources_create_or_update --tool-arg "resource=$(
  yq '.spec.customerGateway.tunnelInterfaceSpec.tcpAdjustMss = 1360 |
      .spec.targetGateway.vpnGatewayId = "vgw-0fedcba9876543210"' \
    aws-vpn/examples/connection/edge1.yaml)"
```

```console
{
  "content": [
    {
      "type": "text",
      "text": "failed to create or update resources: connections.aws-vpn.netclab.dev \"edge1-aws\" is forbidden: ValidatingAdmissionPolicy 'netops-agent' with binding 'netops-agent' denied request: the agent may tune the tunnels, not change the AWS gateway"
    }
  ],
  "structuredContent": {
    "code": 422,
    "reason": "Invalid"
  },
  "isError": true
}
{"error":{"code":"tool_is_error","message":"Tool 'resources_create_or_update' returned isError:true."}}
```

## After the change

```bash
kubectl get connection -n lab
```

```console
NAME        DEVICE   REGION      TUNNEL1   TUNNEL2   ROTATION   SYNCED   READY   RESPONSIVE   COMPOSITION                       AGE
edge1-aws   edge1    us-east-1   ready     ready                True     True    True         connections.aws-vpn.netclab.dev   17m
```

## Simplified for the lab

- The policy checks only the AWS gateway and the tunnels' MSS; a change to any other field
  passes. A policy for production does the opposite: it lists what the agent may change and
  refuses the rest, in a ValidatingAdmissionPolicy as here or in a policy engine such as OPA
  Gatekeeper.
- Every client of the MCP server shares the identity of `netops-agent`. In production each
  agent brings its own, and the MCP server passes it to the cluster.

## Remove

```bash
kubectl delete -k aws-vpn/scenarios/agent-policy
kubectl delete -k aws-vpn/scenarios/agent
```
