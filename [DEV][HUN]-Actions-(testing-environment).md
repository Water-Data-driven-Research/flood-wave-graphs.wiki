In this project we use CI(Continuous Integration) testing environment in github actions for integrity. There are several files that takes an important role in this process of integrity check. 

# `.github/workflows/*.yml`
These `.yml` files are responsible for the GitHub Actions to work, and work the way we want them to. Each `.yml` file is responsible for only one modul integrity test (eg: Data loading, Discharge calculation). In these files we are building a docker image, then creating a container from it, in which we run a pytest for the module.  

## Example

![343910712-f8e69b95-50ce-439f-9dce-384c17d71d0d](https://github.com/user-attachments/assets/a7e9f531-28bd-4d33-a9fb-249466cb827a)

First, we are specifying the triggering event upon which it will run. (`on:`)

Secondly, we are specifying the process we want to do (`jobs:`)
- Here we need to specify what we want to do (`build:`)
- We also need to specify: 
> - What virtual environment we want to use (`runs-on:`)
> - Steps we want to take (`steps:`)
> > - Which type of action we want to use (`uses:`)
> > > - We can specify here that we want to use Git LFS in the build (THIS IS IMPORTANT!!)
> > - What we want to run (`run:`)

In this case first, we are building a docker image from the project directory, and we are specifying the path to the docker file for the docker daemon. Secondly we are creating a docker container from this image, in which the pytest(s) will automatically run.

# Docker file for the build process

We want to build a docker file for basic system integrity check, because if there is a big issue in the project integrity, the build will fail. On the other hand it gives us a virtual machine in which we can play with our little sacred toys, the pytests. 

## Example

![343929000-08719c3a-834f-4495-8d69-682a053d102d](https://github.com/user-attachments/assets/6402eb16-dc27-41f4-add4-60364d88ada9)

This is a bare example of a docker file we use for this CI action docker build test. I won't go into details, because the comments are speaking for themselves. The most important note in this dockerfile is the last row. 

`ENTRYPOINT ["pytest", "ovf_adattisztitas/test/build_test.py"]`

This will run the specified `.py` file with pytest when the image is containerised. 

# The pytest `*.py` file

This file is the core of the whole process, the holy grail of the blue whale. There are various methods how you can test something, for great examples look up the [mesa](https://github.com/projectmesa/mesa/tree/main/tests) repository. In the next example I will show one way to do it. 

## Example

![343934894-951d672f-e69f-4e77-a3e7-38b3643f7846](https://github.com/user-attachments/assets/262b8c8a-9a2c-4720-ad10-964f495d5604)

As you can see, the imports didn't fit on the screen sadly, but they are there. The imports in this case contains only those classes which we want to test. We are testing them by instantiating them, because they are loading the inner data structures within themselves into a member variable, thus if you can instantiate them, they are working correctly. 

### IMPORTANT NOTE!
- In this file the functions names you want to run as tests, should begin with `test_` to let pytest know, it is a test function. 
- The above `pytest` example is the simplest test. If you want to test an algorithm, you need to make several tests with different testing aspects and inputs to check if the algorithm works properly in every scenario. 