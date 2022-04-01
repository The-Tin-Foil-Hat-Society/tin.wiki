# Useful documentation

When it comes to contributing the the Tin, the essential documentation to have is [Flex]() and [Bison](https://www.gnu.org/software/bison/manual/), as well as [GCC](https://devdocs.io/gcc~7/)</br>

For using the language, [this](https://github.com/aaf6aa/tin/wiki/) documentation should provide a detailed understanding of the project.

# Setting Up Tin
Tin can currently be set up by cloning the [main source](https://github.com/aaf6aa/tin) code onto your system with the appropriate [perquisites](https://github.com/aaf6aa/tin#prerequisites).</br>
### Cloning Repository
```
$ git clone https://github.com/aaf6aa/tin.git
```
### Installing Perquisites
```
$ sudo apt-get install build-essential flex bison
``` 
After this, simply use the [Makefile](https://github.com/aaf6aa/tin/blob/main/Makefile) to build the project.</br>
```
$ make tin
```
# Troubleshooting
Make sure you have the outlined versions of both Flex and Bison installed:</br>
- Flex 2.6.4
- Bison 3.5.1</br>
If you run into any unforeseen issues, attempt to recreate the project to ensure that no errors where made,</br>
if the issue persists, please contact a [contributor](https://github.com/aaf6aa/tin/graphs/contributors) about the problem or feel free to post it on the [Issue](https://github.com/aaf6aa/tin/issues) page  of the repository.



