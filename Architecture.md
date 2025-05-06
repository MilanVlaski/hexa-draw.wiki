## MVC
_It has a GUI, so it must be MVC. We will make a big Model, a big View and a big Controller. Hooray!_

I (MV) think that that the Spring and Thymeleaf idea of a Model is pretty terrible and useless, namely, a DTO that is then put into HTML.
As these approaches are unsatisfactory, we intend to document our findings about the Architecture in this page.
## Explaining The Model
A domain model [[definition|Glossary]]
  - Things get complicated when words from the application domain become used in the problem domain. For example, a user is drawing a PCB board, and they refer to that as a diagram. We can say that there are many models at play here:
    - The model in the user's head (domain model)
    - The model in code, one which strives to be the same as the model in the user's head (also called domain model)
    - The application model

The application model has certain rules for how the app operates, and handles user input, transforming it into changes in the domain model. A click outside the border of the app, means nothing in the domain, but a click somewhere on the diagram must be translated into some kind of domain event.
### Proposal 1
- App - helps the user interact with the domain?
- View - displaying the domain model
- Drawing - drawing is a complex implementation of the modeling the user does of the domain in their head, to the domain model in the code, with a representation in the View
- Domain (wires, junction boxes, connectors, data...)

A fun question. What is a Canvas? A view? Part of the app model? Part of the drawing model? A monster?
MV: There's a Canvas, and it has it's components in both the View, and in different models (depends on how many models we come up with)
## Canvas Model

<table>
<tr>
<td>
  <img src="https://github.com/user-attachments/assets/43592160-a4f4-4fde-ae7f-241f9e4118bc" width="800">
</td>
<td>
  The Circuit and its listener are part of the domain layer. The Canvas is part of the application layer, along with its listener. CanvasView and its logic belong to the View layer.

The addition of the Canvas is because there is a lot of logic to do when drawing, and coordinates, that do not belong to the domain layer, which should only know about the logical relationships between components, and the data inside.
</td>
</tr>
</table>