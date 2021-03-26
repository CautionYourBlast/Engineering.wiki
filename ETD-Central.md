# SSH

Generate ssh public/private keys

```bash
$ sh-keygen -t rsa -b 4096
$ chmod 600 ~/.ssh/id_rsa*
```

Add the above SSH key under your AWS account

Add SSH config

```bash
# ~/.ssh/config

Host git-codecommit.*.amazonaws.com
  AddKeysToAgent yes
  UseKeychain yes
  User {SSH_KEY_ID}
  IdentityFile ~/.ssh/id_rsa
```

Replace  {SSH_KEY_ID} with your SSH key id from AWS CodeComit credentials tab

## Code

```bash
$ git clone https://git-codecommit.eu-west-2.amazonaws.com/v1/repos/etdc-infra
$ git clone https://git-codecommit.eu-west-2.amazonaws.com/v1/repos/etdc-code
```