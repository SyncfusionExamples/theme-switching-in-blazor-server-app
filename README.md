# Theme Switching in Blazor Web App

This repository contains a sample .NET 10 Blazor Web App demonstrating how to implement dynamic theme switching using reusable components, a shared layout, and static assets.

## Features

- **Dynamic Theme Switching**: Updates the active Blazor theme without reloading the app
- **Reusable Theme Switcher Component**: Maintains a `ThemeSwitcher.razor` component for consistent UI composition across pages
- **Shared Layout Experience**: Keeps the theme switcher available across all pages via `MainLayout.razor`
- **Runtime Stylesheet Updates**: Swaps theme stylesheets on demand during runtime
- **Interactive Sample Pages**: Includes Home, Counter, and Weather pages demonstrating Blazor functionality
- **Query String Parameter Support**: Enables theme selection and persistence through URL parameters

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BlazorWebApp.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `BlazorWebApp.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

- [Apply Blazor Themes and Switch Dynamically](https://blazor.syncfusion.com/documentation/appearance/themes)
- [Theme Studio for Blazor components](https://blazor.syncfusion.com/documentation/appearance/theme-studio)