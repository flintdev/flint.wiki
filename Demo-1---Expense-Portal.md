This is a simple demonstration to show how flint works to generate application.

## UI Editor

### Drag and drop components in UI Editor

Flint provides a graphic editor for developers to build dynamic web UI just by dragging and dropping components. 
The component library is built and published via the provided plugin framework SDK.

![ui-editor-add-component](https://user-images.githubusercontent.com/3359858/84963185-87b03100-b0bd-11ea-82fe-1922cd2f0b2d.gif)

The properties and interfaces of each component are defined by 3rd-party component developer. Here is an example to show how the parameters of Button component are defined in yaml format. https://github.com/flintdev/material-widgets/blob/master/src/control/Button/config.yaml

Each parameter can be static value or dynamic by binding to global state.

### Bind action function to the component event

This is an example to show how to bind action function to component event. Most components have one or more event interfaces provided to be triggered in the entire lifecycle. It needs to be bind to an action function. 

Action function is the only place where developers need to write code to describe the logic to update global state and/or CRUD data objects.

![ui-editor-event-action](https://user-images.githubusercontent.com/3359858/84963246-b3331b80-b0bd-11ea-80ca-b260f9b9ce55.gif)

## Process Editor

Flint supports all kinds of DAG workflows including parallel steps and break points with manual steps. Each workflow job is triggered by CRUD events of data objects. The trigger condition is defined in the first step of each workflow.

![process-editor](https://user-images.githubusercontent.com/3359858/84963241-af06fe00-b0bd-11ea-91e0-ff22615cfa59.gif)

Developers need to write the code in any support languages to describe the logic of each step and update flow data which is a global variable of each workflow job to pass values across multiple steps.

## Model Editor

The first thing to build application in Flint is to define the data models as all the design pattern of UI and workflows are model-driven. An UML like editor is provided to define the schema of data models.
 
![model-editor](https://user-images.githubusercontent.com/3359858/84963236-ab737700-b0bd-11ea-9f0c-e804857ec8df.gif)

## Source Code Generation

All the work in Flint will finally generate corresponding well structured source code. 

* The UI code is based on React/Redux with a node-proxy on backend to visit external endpoints.
* The process code includes the workflow definitions and executor function of each step.
* Model code is the spec of kubernetes CRD definition.

![code-generation](https://user-images.githubusercontent.com/3359858/84963224-a0b8e200-b0bd-11ea-94ec-2d969766ff91.gif)



