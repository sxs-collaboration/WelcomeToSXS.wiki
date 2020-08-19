SXS has time on a number of computing clusters and supercomputers that you can use. While each machine has a unique system, the easiest thing to do is to get started with **wheeler**, a cluster at Caltech.

In order to get an account, email [Mark Scheel](Personnel) your RSA _public_ key (see instructions on how to do this [here](https://github.com/sxs-collaboration/spec/wiki/Configure-your-secure-shell#create-your-keypair)) and a preferred username. 

Once you have an account, you can ssh into `wheeler.caltech.edu` from the terminal using 

```ssh -X -Y your_username@wheeler.caltech.edu```

substituting in your username (note that you can also add wheeler to your `.ssh/config` file to make the login process easier).

There are detailed instructions about wheeler on [this wiki](https://wiki.black-holes.org/howto/wheeler/general_info?s[]=wheeler) (you will need to a member of the [SXS Github](SXS-Github-Group) to gain access). 

A few general rules for using wheeler include:
* Do not use the head node (the node that you login to) for intense computations - we all share the head node! Either submit a job, or start an interactive job ([see here](https://wiki.black-holes.org/howto/wheeler/general_info?s[]=wheeler))
* Use the debug nodes for debugging
* Something about not submitting 2 hour jobs and thus grabbing the head nodes

