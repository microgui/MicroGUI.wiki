The following tools are used within the application.

## Toolbox

The toolbox is designed to showcase all graphical components and allows the user to drag those onto the canvas. The toolbox is based on a MUI `Grid`, where every component is placed in its own cell. The `container` and `item` properties are used within the `Grid` to determine wether a child is a grid cell or a component within a grid cell.

The dragging functionality is provided by the Node package `react-dnd`.

<img src="https://user-images.githubusercontent.com/72127741/165710767-3b80267f-3c11-4ff9-ae7e-f825032ffc4a.png" width="150">

## Toolbar

The toolbar contains tools that have actions related to the canvas. The available tools are:
* Undo
* Redo
* Clear canvas
* Simulate canvas state
* Save canvas state
* Load canvas state

<img src="https://user-images.githubusercontent.com/72127741/165711486-b60ccdb8-cac5-4c30-bcca-0bf24109e2c6.png" width="400">

## Editbox

The editbox is used for changing attributes of different components. The editbox is shown when a component is selected, and components automatically re-render once an attribute is changed. Some examples of attributes that can be changed for a `Button` is `size`, `variant`, and `color`.

<img src="https://user-images.githubusercontent.com/72127741/165712248-c182f32e-4f4d-4a1a-80ef-24bd8ef0c91a.png" width="150">

### EditSection

An edit section is the part of the editbox where a specific attribute can be changed. The `EditSection` is built on MUI's `Accordion` component and shows which attribute is being changed and a summary of its current value.

<img src="https://user-images.githubusercontent.com/72127741/165716585-cb93acf2-f081-44f5-8f8f-3ec8c82c4df5.png" width="250">

### EditItem

An edit item is the part of the editbox where values are provided for a specific attribute. Once the `EditSection` has been opened, the `EditItem`s are shown. This allows the user to provide values for e.g. `Size` using the `Width` and `Height` items, or a color for the background. 

<p>
    <img src="https://user-images.githubusercontent.com/72127741/165718433-58cdcd51-b86d-4e02-9bdf-217299939882.png" width="250">
    <img align="top" src="https://user-images.githubusercontent.com/72127741/165716777-43876aba-29d6-4566-ae5a-49b7f6256750.png" width="250">
</p>