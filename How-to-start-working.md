# Let's start working

To start working on the project, you will need to 
0. Identify your team and team member (Individually)
1. Register (Individually)
2. Join your team (Individually)
4. clone the repository on your machine (Individually)
5. Install the image library and the get-opt library (Individually)
6. Compile the sample code (Individually)
7. One student from the group copy the features to be implemented (group)

## 0. Team Creation, Student registration and Repository Creation on github and initial configuration

- Teams have been created for you. Go to moodle to know your team.  
- Gather up, one member will create the team on classroom, the other will join
- Follow the registration link to link your github handle and your estia address (without that no grade for you)
- Create or Join the team 

- the repository will be created automatically for you.

You can clone the project using the git client of your choice (smartgit, git extension in vscode ... )

- Clone the project in a folder that contains no accents nor space in the path. 

- Open it with VS Code, install the recommended extensions 
- Select a kit (ctrl+shift+p > "select a kit" ) 
- Download the image and get-opt [libraries](https://github.com/Estia-1a/projetGenieInfo_public/releases/tag/v2.0.1) select the one that match your kit (probably MinGW32 or MinGW64), unzip the content of the libraries in your project 
>
> - src
> - estia-image
>   - include
>     - estia-image.h
>   - lib
>     - libestia-image.a
> - getopt
>   - include
>     - getopt.h
>   - lib
>     - libgetopt.a

## 1. Importing the features to be implemented

From the github page of your project, one member of the team click on the menu Actions. Then on the left navigation select "Import issues from template". Finally click on the right on the button run workflow, and run the workflow on the main branch. 

<img width="1475" alt="Screen Shot 2023-06-07 at 10 39 28" src="https://github.com/Estia-1a/projetGenieInfo_public/assets/5263585/edd26d4c-af10-4d8c-8e2d-1ff811e0c6b3">

This will create issues (it may take some times). Each issue is related to a task you have to do in this project. 


## 2. Helloworld example

The following example is given in `main.c`. 
```c
if ( strncmp( configuration.command, "helloworld", 10 ) == 0 ) {
    /* helloworld() function is defined in feature.h and implemented in feature.c */
    helloWorld();
}
```
This condition is verified when "helloworld" is placed after "-c" when `freud.exe` is launched. Please note that you always have to specify path of an input image after "-f".
```bash
./freud.exe --debug -f images/input/image.jpeg -c helloworld
```
The following structure is used to store the different arguments of command launch.
```c
#define MAX_FILE_COUNT 10 /* Maximum number of files */
#define MAX_LENGTH_COMMAND 25 /* Maximum length of a command */
#define MAX_ARGUMENT_COUNT 5 /* Maximum number of arguments */

typedef struct _config {
    int debug_mode ; /* Debug mode flag --debug */
    char command[MAX_LENGTH_COMMAND] ; /* Command called. Example: helloworld */
    char* filenames[MAX_FILE_COUNT] ; /* Images path. Example: ./images/input/image.jpeg */
    char* arguments[MAX_ARGUMENT_COUNT] ; /* Other arguments. */
} Config ;
```
In `main.c`, to access the specified command you must use `Config` struct like this: `configuration.command`.
In `main.c`, to access the path of input file you must use `Config` struct like this: `configuration.filenames`.

Definition of helloworld() function can be found in `src/features.h`. You have to define prototypes of the other features here.
```c
#ifndef FEATURES_H
#define FEATURES_H


void helloWorld();

#endif
```
Implementation of helloworld() function can be found in `src/features.c`. You have to implement the other features here.
```c
void helloWorld() {
    printf("Hello World !");
}
```
When you finished the implementation of a feature, skip a line and add the name of the relative function in `freud.manifest`. For example, when dimension() is defined and implemented, you must add dimension in the next line in `freud.manifest` like this:
```
helloworld
dimension
```

## 2. Features

You have to begin with Tutorial issues (see [tutorial issues](https://github.com/Estia-1a/projetGenieInfo_template/issues?q=is%3Aissue+is%3Aopen+label%3Atutorial)), Statistics issues (see [statistics issues](https://github.com/Estia-1a/projetGenieInfo_template/issues?q=is%3Aissue+is%3Aopen+label%3Astatistics)), then Colors issues (see [colors issues](https://github.com/Estia-1a/projetGenieInfo_template/issues?q=is%3Aissue+is%3Aopen+label%3Acolors). 
Implementing these issues is the minimum work to get the minimum grade (see [Evaluation - Final Evaluation](https://github.com/Estia-1a/projetGenieInfo_public/wiki/Evaluation#final-evaluation)). <br>
Please refer to the [wiki](https://github.com/Estia-1a/projetGenieInfo_public/wiki/Image) for writing/reading images relative question.

### 2.1 Test your features

You may want to launch your project to test your implemented features. In order to do this, you have two options.<br>
Before launching don't forget to build <img src="https://user-images.githubusercontent.com/16139930/171845028-1613160b-2bbe-4197-bd88-a4c72b283cd1.PNG" height="15"> and install <img src="https://user-images.githubusercontent.com/16139930/171845060-d31bf23a-993a-4250-8228-515d4961b77d.PNG" height="15"> your project ([here](https://github.com/Estia-1a/projetGenieInfo_template/blob/main/Readme.md#4-install) for more details).

#### 2.1.1 Launch in command line

Open VS Code integrated terminal. Type the command: 
```bash
./freud.exe --debug -f <input file name> -c <command name>
```
Replace `<input file name>` by the path of input image. Example: ./images/input/image.jpeg <br>
Replace `<command name>`by the name of the implemented command you want to test. Example: helloworld

<img src="https://user-images.githubusercontent.com/16139930/171844641-e61dbf3e-a505-487c-b925-108705bf827a.PNG" width="600">
<img src="https://user-images.githubusercontent.com/16139930/171844700-8d5a3389-b7f0-4c5d-8fa1-82f5a265983b.PNG" width="600">


#### 2.1.2 Launch with VS Code UI

Open `.vscode/settings.json`. <br>
Replace `images/input/image.jpeg` by the path of the input image you want.<br>
Replace `helloworld` by the implemented command you want to test. 

<table>
<tr>
<td> Before </td> <td> After </td>
</tr>
<tr>
<td>

```json 
{
    "C_Cpp.default.configurationProvider": "ms-vscode.cmake-tools",
    "cmake.debugConfig": {
        "args": [
            "--debug",
            "-f",
            "images/input/image.jpeg",
            "-c",
            "helloworld"
        ],
        "cwd": "${workspaceFolder}"
    },
    "files.associations": {
        "unistd.h": "c"
    },
} 
``` 

</td>
<td>

```json 
{
    "C_Cpp.default.configurationProvider": "ms-vscode.cmake-tools",
    "cmake.debugConfig": {
        "args": [
            "--debug",
            "-f",
            "images/input/another_image.bmp",
            "-c",
            "dimension"
        ],
        "cwd": "${workspaceFolder}"
    },
    "files.associations": {
        "unistd.h": "c"
    },
}
```

</td>
</tr>
</table>

Click on run <img src="https://user-images.githubusercontent.com/16139930/171848700-2aac9025-b665-44c9-b9ec-fa9e139231c9.PNG" height="15">.<br>
