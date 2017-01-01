# User guide

Basic user guide. For more information you can contact me.

## Importing/exporting model from/to an XML file and visualizing it

Example of these operations can be found in `tests/test_example_from_manual`.

## Modyfing model

A user may want to change all elements names from model presented in Figure 4.5 by
adding ’ v1’ to them. In GUI-based editors they would have to click and type many times, but
using the DMN Python library it is the matter of one simple loop.

`for elem in model.element_list:
    elem.name = elem.name + ' v1'`

DMNVisualisation.display_model(model)`

Addition of an element is equally simple. If Determine Personal Credit Rating from the same
model would need another input, Persons Age, referencing to Persons Data item definition, it
could be made as follows:

`age_input_data = InputDataElement(name = 'Persons Age', id = 'personsAge_id')
age_input_data.variable = InputElementVariable(name = 'Persons Age', id = 'personsAge_ii')
model.add_element(age_input_data)
model.create_requirement(from_elem = age_input_data, to_elem = model.get_element_by_name('Determine Personal Credit Rating'), type = 'information')`

## Creating model from scratch

Let’s say user wants to create the model presented on Figure 5.1.



This is how to create these elements, requirements and one decision table. Note that this
code is incomplete, it just shows basic operations:
