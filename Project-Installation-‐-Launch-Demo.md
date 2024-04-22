## Prerequisites

- You must have a **mac** 🍎 with minimal version at **14.0** (Sonoma).
- You must be **admin** of your mac.

## Tools

To launch the project, you need to install some tools.

### Xcode

- Install Xcode from the [AppStore](https://apps.apple.com/fr/app/xcode/id497799835?mt=12).
- When Xcode asks you (at the first launch), download at least the iOS version/simulators.

### Homebrew

1. Open the terminal.
2. Write this command line: 

```/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)".```
        
**Info**: the password requested during the installation is **your mac passsword**.

3. If you have a mac with **Apple chip** (M1, M2, ...), you need to write this command:

```eval $(/opt/homebrew/bin/brew shellenv)```

4. Then, write the command line to save the homebrew path on your mac:

```export PATH="/opt/homebrew/bin:$PATH"```
AND
```echo 'export PATH="/opt/homebrew/bin:$PATH"' > ~/.zshrc```

5. Write this command line to check if the **brew** was installed correctly: ```brew -v```. 
The terminal should display something like: ```Homebrew 4.1.12```

6. Write this command line to check if the **brew** is correctly located: ```echo $PATH```/
If Homebrew is present in the result list, it means that Terminal is now successfully able to locate the Homebrew executable.

If you have some troubles during the installation, please check the [documentation](https://brew.sh/).

### Xcodegen

We using Xcodegen to generate the project.

**Info**: To install Xcodegen on your mac, you need to have homebrew installed on your mac ([see above](#homebrew))

1. Open the terminal.
2. Write this command line:
```brew install xcodegen```

4. Write this command line to check if the **xcodegen** was installed correctly: ```xcodegen -h```. 
The terminal should display something started by: ```Usage: xcodegen [options]```

If you have some troubles during the installation, please check the [documentation](https://github.com/yonaskolb/XcodeGen).

## Get the project

There are 2 possibilities to get the project and launch it on your mac :

### 1. Terminal (recommended method)

#### Download the project from Terminal.

1. On terminal, go to the folder where you want to put the project. (example: ```cd Desktop```). You can also create a folder like this: ```mkdir Spark``` .
2. Then write ```git clone https://github.com/adevinta/spark-ios.git``` to clone the project.
3. Then go to the project: ```cd spark-ios```.
4. Check if there is many files/folders when you write ```ls```.

### 2. Github

#### Download the project from Github.

1. Go to the [Spark Github](https://github.com/adevinta/spark-ios).
2. Tap on the **<> Code** button (it's a green 🟢 button).
3. Tap on **Download ZIP**.

### Change branch

By default, when you get the project, the branch is ```main```.

You can check the all the branches on the github.

There is many possibilities to change the branch but the simplest is to use the terminal:
1. Open the terminal
2. Go to the **spark-ios** folder.
3. Write the command line with the name of the branch (here *myBranch*) you want ```git checkout myBranch```.
4. To make sure you are up to date, just write the command line ```git pull```.
5. Run xcodegen again ```xcodegen```

The last step is very important, if you don't do that, the project might not compile.

You can show the **current branch** on the top left on Xcode, at the right of the ► button.

![CurrentBranch](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/project-installation/current_branch.png) 

## Launch Spark

1. On terminal, go to the **spark-ios** folder.
2. Launch this command line to generate the project. ```xcodegen```.
3. Then write this command line: ```open Spark.xcodeproj``` and Xcode should open. 
4. Wait for the dependency installations to be completed (the line of the dependencie must be opaque and not semi transparent).

![Dependencies](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/project-installation/dependencies.png)

On Xcode, you need to change the target to launch the demo.
- Tap at the top middle bar, found a **🟨 Spark** or **🟨 SparkCore** button
- Change to **SparkDemo**.

![Target](https://github.com/adevinta/spark-ios/blob/main/wiki_assets/project-installation/target.png)

Then launch the demo, two options:
- Tap on the ► button at the top left.
- On your keyboard, tap on **command+R**.

### Change simulator

You can also change the simulator:
- the iPhone (14 pro, 14, 15, ....)
- the iOS version (iOS 16, 17, ...)

To do that,
- At the right of the target ([see above](#launch-spark)), tap on the right button.
- Select the simulator you want.

**Note**: Our minimum target is iOS 15, you can download the laster iOS 15 and 16.

If you want to download others **iOS simulators**:
1. On the top menu, tap on **Window** tab.
2. Tap on **Device and Simulator**.
3. On the left panel, tap on **Simulators**.
4. On the bottom left, tap on ✚.
5. Complete the form and/or follow the instructions.

### Troubles

#### Brew

If for any know/unknow reason the brew **command lines** no longer work, please try to reinstall completly homebrew ([see above](#homebrew))