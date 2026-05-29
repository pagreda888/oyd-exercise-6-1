# oyd-exercise-6-1

VPC Network Isolation for Ruta Express — Terraform exercise.

## Evidence

### `terraform state list`

```
aws_internet_gateway.this
aws_route_table.public
aws_route_table_association.public[0]
aws_route_table_association.public[1]
aws_security_group.app
aws_security_group.web
aws_subnet.private[0]
aws_subnet.private[1]
aws_subnet.public[0]
aws_subnet.public[1]
aws_vpc.this
```

### `terraform output`

```
app_sg_id = "sg-0b7217d8d370b4e3f"
private_subnet_ids = [
  "subnet-04129c855e46cac1b",
  "subnet-0533562f6428c0463",
]
public_subnet_ids = [
  "subnet-05fc40ff59a29dbdc",
  "subnet-0915a3c2543b8f7a1",
]
vpc_id = "vpc-0798dd44f81110a48"
web_sg_id = "sg-09325b77364f487a3"
```
