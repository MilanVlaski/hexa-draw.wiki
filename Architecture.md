## MVC
_It has a GUI, so it must be MVC. We will make a big Model, a big View and a big Controller. Hooray!_

I (MV) think that that the Spring and Thymeleaf idea of a Model is pretty terrible and useless, namely, a DTO that is then put into HTML.
As these approaches are unsatisfactory, we intend to document our findings about the Architecture in this page.

The term __domain__ will be often used. We mean domain, as the _problem domain_, or the problem the user is trying to solve, using our app. A useful heuristic is that the domain model in our code should be implemented in the pure programming language of choice, without any libraries.
### Proposal 1
- App - helps the user interact with the domain?
- View - displaying the domain model
- Drawing - drawing is a complex implementation of the modeling the user does of the domain in their head, to the domain model in the code, with a representation in the View
- Domain (wires, junction boxes, connectors, data...)

A fun question. What is a Canvas? A view? Part of the app model? Part of the drawing model? A monster?
MV: There's a Canvas, and it has it's components in both the View, and in different models (depends on how many models we come up with)