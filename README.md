# Blazor DataGrid Batch Editing

## Overview

This sample demonstrates how to enable and use batch editing in the [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) component. Batch editing allows users to modify multiple cells across different rows without immediately committing each change. All pending modifications can be reviewed and saved together, making data entry scenarios faster and reducing the number of individual update operations performed by the grid.

## Features

- Uses the Syncfusion Blazor DataGrid (`SfGrid`) component to display tabular order data.
- Configures grid editing through the `GridEditSettings` configuration.
- Enables batch update behavior by setting the grid edit mode to `EditMode.Batch`.
- Allows editing multiple cells and rows before committing changes.
- Demonstrates client-side batch modification workflow where changes are accumulated and saved together instead of being applied immediately after each edit.
- Displays editable order records generated from the sample data source in the `Data` folder.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BatchEditingSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `BatchEditingSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid batch editing documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/batch-editing

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
