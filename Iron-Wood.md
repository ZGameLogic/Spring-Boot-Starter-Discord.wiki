# Introduction
Iron wood is a service that allows the user to define discord components via XML templates. These templates are parsed via [Thymeleaf](https://www.thymeleaf.org/) and the corresponding components created. Integration with annotated discord events allows the user to either return a string of the template they would like to respond with or define the template in the annotation itself with the document field. A new Model object can be injected in the method parameters of a discord mapping to allow custom key/value pairs to be injected into Thymeleaf. Iron wood also has integrations with the Resource Service. This automatically populates the Iron wood model with all the application emojis and their corresponding mentionable. This allows you to reference them in the templates like so: `th:text="${emojis['emoji-name']}"`. Models also support the ability to add action rows onto the response (for Embed messages) allowing you to have buttons or select menus in a reply.
# Modals
[Modals](https://discordjs.guide/legacy/interactions/modals) can be generated via one of the xml templates. A basic modal needs to have and `id` and `title` attribute as well as at least 1 and at max 5 child elements. These child elements are the inputs.
```xml
<modal xmlns="com.zgamelogic.modal" id="test-modal" title="Enter your name">
    <input id="firstname" label="First Name" />
    <input id="lastname" label="Last Name" />
</modal>
```
This modal template generates this modal in discord: 

<img width="481" height="410" alt="image" src="https://github.com/user-attachments/assets/cffc132b-f500-4116-b200-506da3b22c07" />

### Modal element
`<modal ... />`
| attribute | type   | default | required |
| --------- | ------ | ------- | -------- |
| id        | String |         | yes      |
| title     | String |         | yes      |

The following elements are children to the Modal element

### Input element
Used to make an input element for a modal.

`<input ... />`
| attribute   | type    | default | required |
| ----------- | ------- | ------- | -------- |
| id          | String  |         | yes      |
| label       | String  |         | yes      |
| label-desc  | String  |         |          |
| style       | String  | short   |          |
| required    | boolean | true    |          |
| min-length  | int     | -1      |          |
| max-length  | int     | -1      |          |
| value       | String  |         |          |
| placeholder | String  |         |          |

### Display element
Used to add text to a modal. In the current modal schema, this element has no attributes.

`<display />`

### Checkbox Group element
Used to add a group of check boxes to the modal.

`<checkbox-group ... />`
| attribute   | type    | default | required |
| ----------- | ------- | ------- | -------- |
| id          | String  |         | yes      |
| label       | String  |         | yes      |
| label-desc  | String  |         |          |
| required    | boolean | true    |          |
| min         | int     | -1      |          |
| max         | int     | -1      |          |

In the checkbox group you can add checkbox child elements.

`<checkbox ... />`
| attribute   | type    | default | required |
| ----------- | ------- | ------- | -------- |
| label       | String  |         | yes      |
| value       | String  |         | yes      |
| description | String  |         |          |
| checked     | boolean | false   |          |


### Radio Group element
Used to add a group of radio buttons to the modal.
`<radio-group ... />`
| attribute   | type    | default | required |
| ----------- | ------- | ------- | -------- |
| id          | String  |         | yes      |
| label       | String  |         | yes      |
| label-desc  | String  |         |          |
| required    | boolean | true    |          |

In the radio group you can add checkbox child elements.

`<radio ... />`
| attribute   | type    | default | required |
| ----------- | ------- | ------- | -------- |
| label       | String  |         | yes      |
| value       | String  |         | yes      |
| description | String  |         |          |
| default     | boolean | false   |          |

### Select element
Used to add a string select menu to the modal.

`<select ... />`
| attribute | type | default | required |
| --------- | ---- | ------- | -------- |
| id | String | | yes |
| label | String | | yes |
| placeholder | String | | |
| required | boolean | | |
| min | int | | |
| max | int | | |

Add one or more `<option ... />` children:

| attribute | type | default | required |
| --------- | ---- | ------- | -------- |
| label | String | | yes |
| label-desc | String | | |
| value | String | | yes |
| description | String | | |

### Entity Select element
Used to add an entity select menu to the modal.

`<entity-select ... />`
| attribute | type | default | required |
| --------- | ---- | ------- | -------- |
| id | String | | yes |
| label | String | | yes |
| label-desc | String | | |
| targets | String list | | yes |
| required | boolean | | |
| min | int | | |
| max | int | | |

Valid target values are `role`, `user`, and `channel`; combine multiple values in the `targets` attribute with whitespace.

# Embeds
# Polls
# Component Messages
Coming soon