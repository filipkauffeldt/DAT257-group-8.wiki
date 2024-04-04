# Blazor

- Blazor WASM is used in this project to build the front end. We have decided to use the Radzen UI library for components like graphs or data tables.
- Components that can be reused in other parts of the UI should be in a separate `.razor` file so that can be reused.
- Each component that we create should be in its own `.razor` file in the `/components` directory.
- Every component should have the following structure:
  - `Component.razor` contains the HTML and parts that are shown to the user.
    - `Component.razor.cs` is a `partial` class with the same name as the component. This file contains all the logic for a component written in `C#`.
    - `Component.razor.css` contains the styling that is specific for the component.