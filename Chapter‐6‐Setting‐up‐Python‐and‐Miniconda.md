# Steps for Setting up Miniconda and Python

Unlike R, where we installed the language first, followed by the RStudio integrated development environment, in Python we will install a package manager called Miniconda. We will then install the integrated development environment, Visual Studio Code. Finally, we will create a virtual environment and install a specific version of Python within that environment.

## Part 1: The MiniConda package manager

A *package* is a collection of code that is usually written by someone else and shared with the development community, and it performs a useful function such as data storage, analysis, or visualization. A *package manager* makes a package accessible to your code and manages any updates made by the package developer.

Package managers for Python include Pip and Conda. Conda is more flexible and allows the installation of Pip packages. The following shows you how to install a version of Conda, Miniconda, which allows you to install packages as needed, versus Anaconda, which pre-installs many packages that you may not need.

1. Goto https://docs.anaconda.com/free/miniconda/miniconda-install/ 
![image](https://github.com/user-attachments/assets/fbf14925-9a38-44a6-a4d1-9e427e6dae88)

2. Click on the *graphical installer* appropriate for your operating system (Windows, macOS, or Linux), and follow all installation instructions. Successful installation will result in the ability to run the command line app, *Anaconda Prompt (miniconda3)*:
![image](https://github.com/user-attachments/assets/b295e5a0-5cb4-4185-9998-ecb003ff6edc)

Using the command line app can be cumbersome during development and analysis. Instead, we will use the Visual Studio Code integrated development environment (IDE) and perform any package management tasks within the IDE.

## Part 2: The Visual Studio Code IDE

1. Goto https://code.visualstudio.com/Download
![image](https://github.com/user-attachments/assets/515ef2fd-975d-49c4-a929-09d2dd38a7da)

2. Click on the button to install the version appropriate for your operating system (Windows, Linux, or Mac) and follow all installation instructions. When finished, run the Visual Studio Code app:
![image](https://github.com/user-attachments/assets/74d989b1-ed4e-4396-971b-4e7b5b293e9a)


## Part 3: Setting up an Environment for SLAM

1. Create a new folder named SLAM, using your operating system's file manager; then open that folder in Visual Studio Code. Note: Your screen will look different from mine as I have been using Visual Studio Code for a while. 
![image](https://github.com/user-attachments/assets/d8af5273-9e40-4e27-b2ba-2916280a49c9)

2. Click View (menu) > Terminal (menu item). This brings up a terminal that you can use to create a conda environment, which will hold all the packages you will be using in this book.
![image](https://github.com/user-attachments/assets/d01e8eb6-d969-4546-bec6-18fc29882ce5)

3. Type **conda create --name SLAM python=3.12** and accept all defaults. This will create an environment named SLAM with the latest version of python (3.12 as of the writing of this book)
![image](https://github.com/user-attachments/assets/84369d61-e333-4017-b9e2-59419234b702)

4. Type **conda activate SLAM**
![image](https://github.com/user-attachments/assets/a6be4ecb-b76e-4954-b7a3-08a35d7c6101)

Environments serve as dedicated spaces where you can store distinct sets of packages tailored to individual research projects. For instance, suppose you are conducting a research project on social networks. In this case, you might only need packages related to social network analysis. On the other hand, if you are working on an artificial intelligence (AI) research project, it would necessitate a different set of packages, specifically those designed for AI tasks. By using separate environments for each project, you can manage your packages more efficiently, ensuring that each project has access to the specific tools it needs without any unnecessary extras. This approach also helps prevent potential conflicts between packages required for different projects.

