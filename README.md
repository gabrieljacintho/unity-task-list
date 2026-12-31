# Task List for Unity Editor

A lightweight **Unity Editor** task management window built with **C#**, **UI Toolkit (UXML/USS)**, and **ScriptableObject** persistence so developers can track project tasks directly inside the Unity Editor.

## Features

- Custom `EditorWindow` (`TaskListEditor`) docked anywhere in the Unity Editor layout
- Declarative UI layouts and styling separated into **UXML** (`TaskListEditor.uxml`, `TaskItem.uxml`, `Notification.uxml`) and **USS** (`TaskListEditor.uss`)
- Persistent task storage using `ScriptableObject` assets (`TaskListSO`)
- Reusable modular UI components (`TaskItem`, `Notification`)

## Tech Stack

- Unity Editor Scripting, C#, UI Toolkit (UXML / USS), ScriptableObjects

## Installation

1. Clone this repository or copy the `Assets/TaskList` folder into your Unity project's `Assets/` directory.
2. Open the Task List window from the Unity Editor menu bar.

## Screenshots

![Screenshot_1](https://github.com/gabrieljacintho/unity-task-list/assets/64656746/983a1c9d-34c6-4c56-b182-d0a3ca92fbb4)
![Screenshot_2](https://github.com/gabrieljacintho/unity-task-list/assets/64656746/6d28c874-4b36-47ff-b7a2-2e860addaaf2)
