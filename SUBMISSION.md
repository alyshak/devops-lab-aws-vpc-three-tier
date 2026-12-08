# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `notes.md` with your CIDR plan and the commands you used (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Show the route table of each tier (`aws ec2 describe-route-tables`). Which one has the internet gateway, which has the NAT, which has neither, and what does that mean for the data tier?

**Your answer:**

Web (alisha-public-rt) uses the Internet Gateway to reach the internet.
App (alisha-app-rt) uses the NAT Gateway to send requests to the internet and get replies.
Data (alisha-data-rt) has neither gateway. The databases can talk to allowed resources inside the private AWS network, but they have no route to the public internet.

### Q2. Paste the security groups and the network ACL of the data tier. Why do you need both? Which one is stateful and what does that mean for the return traffic?

**Your answer:**

clippy-data
clippy-app

We use both because the security group protects the database, while the network ACL protects the whole subnet.

The security group is stateful. It remembers the connection and lets replies through automatically. The network ACL is stateless, so it needs a separate rule to let the replies out.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

PASS  no AWS keys in the repository
Your handle: alisha (the checks look only at resources tagged student=alisha)
== The VPC and its six subnets ==
PASS  exactly one VPC tagged lab=aws-vpc-three-tier and student=alisha, a /16 in private address space
PASS  six subnets, two per tier, tagged Tier = web, app, data
PASS  each tier spans two different availability zones
PASS  subnets are /24 to /26, inside the VPC and do not overlap
PASS  only the web subnets give servers a public IP automatically
== Routes: who can reach the internet ==
PASS  web subnets: 0.0.0.0/0 goes to an internet gateway
PASS  app subnets: 0.0.0.0/0 goes to a NAT Gateway (out, not in)
PASS  data subnets: NO default route at all (no internet gateway, no NAT: not in either direction)
PASS  a NAT Gateway is available and sits in a WEB (public) subnet
PASS  the NAT Gateway and its Elastic IP are tagged student=alisha (the teardown finds them by that tag)
PASS  an internet gateway is attached
== Security groups: each tier trusts only the one in front of it ==
PASS  security groups clippy-web, clippy-app and clippy-data exist
PASS  clippy-web: 80 and 443 from anywhere, nothing else
PASS  clippy-app: port 8000 from the clippy-web group only
PASS  clippy-data: port 5432 from the clippy-app group only
== The network ACL on the data subnets (the second lock) ==
PASS  a custom network ACL is associated with BOTH data subnets
PASS  inbound: TCP 5432 allowed from each app subnet, nothing else allowed
PASS  outbound: the replies (ephemeral ports 1024-65535) allowed to the app subnets only
PASS  no rule allows 0.0.0.0/0 on that ACL

ALL CHECKS PASSED (20/20)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218, region us-east-1, handle alisha
PASS  no VPC tagged student=alisha
PASS  no NAT Gateway tagged student=alisha (it bills every hour)
PASS  no Elastic IP tagged student=alisha
PASS  no internet gateway, subnet or security group tagged student=alisha

TEARDOWN VERIFIED (4/4) in account 686699774218
