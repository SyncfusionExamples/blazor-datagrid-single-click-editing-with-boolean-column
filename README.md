# Blazor DataGrid - Single Click Editing with Boolean Column

## Overview

This sample demonstrates how to perform single-click editing of a Boolean column in the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). Instead of entering the grid's standard edit mode, the sample renders an `SfCheckBox` component inside a Grid column template, allowing users to update Boolean values directly with a single click. This approach provides a faster editing experience for status, flag, and selection-based fields while keeping the grid data source synchronized with user interactions.

## Key Features

- Uses the Syncfusion Blazor `SfGrid` component to display tabular data.
- Renders an `SfCheckBox` component inside a Grid column template.
- Associates the checkbox with a mapped data field so Boolean values can be updated directly.
- Demonstrates single-click editing behavior without requiring users to enter the grid's normal edit mode.
- Updates the underlying grid data source immediately when the checkbox value changes.
- Provides a practical example of template-based editing for Boolean fields in a Syncfusion DataGrid.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`SingleClickEditing.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `SingleClickEditing.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid editing documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/editing#update-boolean-column-value-with-a-single-click

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
