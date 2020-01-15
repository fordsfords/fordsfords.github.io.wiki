Things I forget.

__TOC__


== Unux stuff ==

=== Shared ssh keys ===

Let's say your account name is "sford" and you want to be able to log into the machine "blunjo" from your laptop without password.

Log into blunjo. These commands might not be necessary, but for completeness:
<pre>
cd $HOME
mkdir .ssh
chmod 700 .ssh
</pre>

Then for sure do these (still on blunjo):
<pre>
cd .ssh
touch authorized_keys
chmod 600 *
</pre>

From your laptop, these commands are almost certainly not necessary, but for completeness:
<pre>
cd $HOME
mkdir .ssh
chmod 700 .ssh
</pre>

Then for sure do:
<pre>
cd .ssh
ls
</pre>
If the files "id_rsa" (private key) and "id_rsa.pub" (public key) already exist, skip the following step. Otherwise enter:
<pre>
ssh-keygen -b 2048 -t rsa -C sford
</pre>
Just hit enter for the prompts.

Then (still on laptop):
<pre>
scp id_rsa.pub sford@blunjo:.ssh/authorized_keys
</pre>
You'll need to supply your password this time. But from now on, it should work without password.