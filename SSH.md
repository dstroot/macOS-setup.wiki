## Introduction

If you use SSH (Secure Shell) to connect to any remote hosts via the command line, you can simplify the process.

### Create an SSH config file.

`touch .ssh/config`

Add the following contents, changing the variables for any hosts that you connect to. Using the below will connect to `-i key.pem example-user@example.com`. You can remove the IdentityFile if you don’t connect with a pem key. The output will then simply be `example-user@example.com` and you’ll be prompted for password authentication.

```sh
Host example
    HostName example.com
    User example-user
    IdentityFile key.pem
```

Now just run the alias to connect.

`ssh example`

### Generate SSH key

You can generate an SSH key to distribute.

`ssh-keygen -t rsa -b 4096 -C "email@email.com"`
