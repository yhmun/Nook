# EC2 Setup (Amazon Linux 2023)

This guide covers creating a basic EC2 instance for Nook. It assumes an x86_64 Amazon Linux 2023 AMI.

## Create the instance

1. In the AWS console, open **EC2** and choose **Launch instance**.
2. Choose the latest **Amazon Linux 2023 AMI** for x86_64.
3. Select an instance type and storage size appropriate for the services you plan to run. Review the costs for your AWS Region.
4. Create or select a key pair. Store the private key securely; do not add it to this repository.
5. Create a security group that allows SSH (TCP 22) only from your IP address. Add service ports only when needed, and restrict their source to the intended clients.
6. Launch the instance and wait for its status checks to pass.

## Connect to the instance

From a terminal with OpenSSH, connect using the private key and the instance's public DNS name or IP address:

```sh
chmod 400 ./ec2.pem
ssh -i ./ec2.pem ec2-user@<PUBLIC_DNS_OR_IP>
```

Replace the placeholder with the instance's public DNS name or IP address.

## Install Docker

Install Docker Engine from the Amazon Linux repositories and enable the service:

```sh
sudo dnf update -y
sudo dnf install -y docker
sudo systemctl enable --now docker
```

To run Docker commands without `sudo`, add `ec2-user` to the `docker` group:

```sh
sudo usermod -aG docker ec2-user
```

Reconnect to the instance for the group change to take effect. Membership in the `docker` group grants root-equivalent control of the instance; only add trusted users.

## Install Docker Compose

Install the Compose CLI plugin for x86_64:

```sh
mkdir -p "$HOME/.docker/cli-plugins"
curl -fSL https://github.com/docker/compose/releases/download/v5.6.0/docker-compose-linux-x86_64 \
  -o "$HOME/.docker/cli-plugins/docker-compose"
chmod +x "$HOME/.docker/cli-plugins/docker-compose"
docker compose version
```

For an ARM-based instance, use the `aarch64` Compose release instead of `x86_64`.
Manual installation does not auto-update; review new releases and update the pinned version when needed.

## Run Nook

Clone the repository using an authentication method configured for the instance:

```sh
git clone <REPOSITORY_URL> Nook
cd Nook
```

Replace `<REPOSITORY_URL>` with the repository URL. Create the external volumes
and configure the PostgreSQL password as described in the
[persistent data guide](persistent-data.md). Create the site directory and
deploy the frontend as described in the
[frontend development guide](frontend-development.md). Then validate and start
the services:

```sh
docker compose config --quiet
docker compose up -d
```

## References

- [Get started with Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Amazon Linux 2023 User Guide](https://docs.aws.amazon.com/linux/al2023/ug/)
- [Install the Docker Compose plugin](https://docs.docker.com/compose/install/linux/)
