## Symptoms
The symptom of most ssh problems is that you are asked for a password that doesn't exist. For example:
```
[scheel@frontera]$ git clone git@sxs-archive.tapir.caltech.edu:SimAnnex
git@sxs-archive.tapir.caltech.edu's password:
```

## Troubleshooting ssh problems with ssh-add -l

The first thing I try is typing `ssh-add -l` (where the last character is a lowercase L, not the number 1).  The output should be something like
```
3022 SHA256:rsDf7qJJQloXxItARsAst3Q5wVT5xzphwtezy7a7rQR scheel@shrike (RSA)
```
which identifies a key that your ssh agent holds.  If it says something along the lines of`The agent has no identities` then it is usually one of two problems:
  1. If `ssh-add -l` fails on a machine you are physically touching, then the problem is that you have not enabled your key by typing in a passphrase since the last time you logged in. To fix this, type `ssh-add` and it will prompt you for a passphrase and enable your key. (If this doesn't work, you may need to first type ``eval `ssh-agent` ``).
  2. If `ssh-add -l` fails on a remote machine (i.e. one that you are not physically touching), then either you have not enabled your key on your *local* machine (i.e. case 1. above, so check `ssh-add -l` on your local machine), or you don't have ssh-agent forwarding working correctly. The usual fix for ssh-agent forwarding problems is to add `ForwardAgent yes` to your `$HOME/.ssh/config` **on your local machine**.  For example:

        ```
        Host frontera
          ForwardAgent yes
        ```

        Instead of enabling ssh forwarding for each machine individually, you can also enable it for all machines by adding the following to your `$HOME/.ssh/config`:
        ```
        Host *
           ForwardAgent yes
        ```

## Remote machine still asking for password?

New versions of OSs on your local machine may deprecate using `rsa` for `ssh-keygen` by default. In this case, the remote machine (if it has an old key) will still ask for a password. If you type `ssh -vv <remote machine>` on the local machine, the error message you get would include a phrase `send_pubkey_test: no mutual signature algorithm`. 

The solution is to add `-o PubkeyAcceptedKeyTypes=ssh-rsa` to the `ssh` command, or add 
```
PubkeyAcceptedKeyTypes ssh-rsa
```
to your local `~/.ssh/config` in the section for the remote machine you are accessing.