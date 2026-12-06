## Getting Started

Welcome to the VS Code Java world. Here is a guideline to help you get started to write Java code in Visual Studio Code.

## Folder Structure

The workspace contains two folders by default, where:

- `src`: the folder to maintain sources
- `lib`: the folder to maintain dependencies

Meanwhile, the compiled output files will be generated in the `bin` folder by default.

> If you want to customize the folder structure, open `.vscode/settings.json` and update the related settings there.

## Dependency Management

The `JAVA PROJECTS` view allows you to manage your dependencies. More details can be found [here](https://github.com/microsoft/vscode-java-dependency#manage-dependencies).


# Verity

A JavaFX desktop planner.

## How to run

1. Install a recent JDK (Java 25 was used; 21 or newer should work) from adoptium.net.
2. Install VS Code and the **Extension Pack for Java**.
3. Download the **JavaFX SDK 27.0.1.1** from gluonhq.com/products/javafx.
   Pick the right OS and chip: Windows x64, Mac aarch64 (M1 or newer), or Mac x64 (Intel).
   Unzip it somewhere permanent.
4. In VS Code, open the **App** folder (File, Open Folder).
5. Open `.vscode/settings.json` and `.vscode/launch.json` and replace
   `C:/PATH/TO/javafx-sdk-27.0.1.1/lib` with the path to the `lib` folder inside your JavaFX download.
   (Example on Mac: `/Users/yourname/javafx-sdk-27.0.1.1/lib`)
6. Press **F5** (Run, Start Debugging) and choose **Verity**.

The SQLite jar is already included in `lib`. Run `Main`, not `VerityApp`.
