To access computer clusters from local machines (e.g. laptops) to run code or do remote visualizations, you will need to use the _secure shell_ or SSH. SSH allows you to securely login to other machines and to copy files around (see, for example, [OpenSSH](http://www.openssh.com/) for more detailed information).

The most important feature for everyday use of SSH is that no passwords are necessary once you have completed setting up the public-private key authentication. Besides this large convenience payoff, you also enjoy extra security. You must also have keys in order to access the SpEC or SpECTRE code, Wheeler cluster, and some other machines as well.  This page describes how to set up SSH authentication.

Assuming you are running Linux or Mac OS X on your laptop or workstation, `ssh` should already be available in terminal.  Here's what you need to do to start using it.


## Create your keypair
> If you already have an SSH keypair, skip to [Share your public key](#share-your-public-key).

This step should be done only on a machine where your hands are physically touching the keyboard. **Don't do this on remote machines**, since it's a security risk.

To start using SSH, there are two ways to generate a keypair:
1. Using a legacy RSA method. Lot's of older systems (like Wheeler, CCEAnnex, SimAnnex) may require this type of keypair. However, lots of newer systems may require a more modern keypair (like ed25519).
```
cd ~/.ssh
ssh-keygen -t rsa -C "<your-email@example.com>"
```
with the placeholder `<your-email@example.com>` replaced with your own information. If the directory `~/.ssh` doesn't exist, create it.

2. Use `ed25519`. This is the method that [GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) recommends for creating a keypair.
```
ssh-keygen -t ed25519 -C "<your_email@example.com>"
```
where, again, replace `<your-email@example.com>` with your email.

Both of these methods will ask for a passphrase, which is just a long password where spaces are allowed.  You will need to type your passphrase only once in a while on your machine, so make it good and long. **Do not use an empty passphrase.**

When the program finishes, it will have created two files inside `~/.ssh` directory:

* `id_rsa` (or `id_ed25519`) : this is _private key_, and you should keep it private. Don't give it to anyone or copy it to another machine.
* `id_rsa.pub` (or `id_ed25519.pub`) :  this is _public key_.  This is what you will give to the administrators of any systems or copy into remote machines you would like to use. Your public key is not sensitive and you can freely distribute it, post it on the web, or print it out on flyers and put them on the bulletin board.

It's okay to have separate private keys on different machines where your fingers are physically touching the keyboard (one on your desktop, one on your laptop, etc). However, again, **you should not create a private key on (or copy a private key to) any remote machine**.

> For ssh access between remote machines, use SSH agent forwarding.

## Share your public key

#### Access to clusters

You will need your public key to access computer clusters. Follow the instructions on the HPC system you want to access. By copying your public key into clusters, you can achieve password-less remote access!

* If you need an access and you have never logged in before, email your public key to Mark, Harald, or Larry, (as an attachment please, no copy-n-paste).

* If you want to add a new key for remote access (e.g. setting up SSH on a new laptop you just bought :partying_face:) and you already have a key to access those remote machines, add your new public key to `~/.ssh/authorized_keys` of the remote machine.


#### Access to SXS repositories / Github

[Follow these instructions to add you public ssh key to your GitHub account.](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) You can add multiple public keys to your account (e.g. for your laptop in home, desktop in office, etc.)


## Using `ssh-agent`

Now you should be able to log in to the remote machine without your password --- but you still need your passphrase. We'll now set up the local computer to 'remember' your key in its memory, so that you can `ssh` without entering a password or passphrase.

On your **local** computer, run
```
ssh-add
```
and you will be prompted for your passphrase. You won't need to enter the passphrase again until the next time you log in.

You shouldn't do this on an untrusted machine. If someone manages to get root on that machine, it's conceivable (though unlikely) that they could decrypt your key. Or, they could just login as you and use your decrypted key.


## Configuring SSH

You can customize your SSH experience by editing the file `~/.ssh/config` on all computers you use.  Here is an example of configuration file with common options:
```
Host *
  ServerAliveInterval 300
  ForwardX11 yes

Host wheeler
  HostName wheeler.caltech.edu
  User my_account_name
```

The first block (`Host *`) sets default options for all hosts.
* "ServerAliveInterval 300" option prevents timeouts (connection killed because nothing has been sent over it for a while). This command will ping the server every 300 seconds (in this case) to keep the connection active.
* "ForwardX11 yes" allows the remote machine to open X11 windows on your local machine.

Next, there are host-specific options with the full host name. `Host wheeler` block allows you to replace a full `ssh` command
```
ssh my_account_name@wheeler.caltech.edu
```
with a simpler one
```
ssh wheeler
```


## Troubleshooting
* See [SSH troubleshooting](https://github.com/sxs-collaboration/WelcomeToSXS/wiki/SSH-troubleshooting) page of our Wiki.

## See also
* [GitHub docs on SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* [SXS wiki on ssh keys](https://github.com/sxs-collaboration/wiki.black-holes.org/blob/main/pages/documentation/howto/sxs-archive/sxspublickey.md)