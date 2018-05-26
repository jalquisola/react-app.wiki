## Component State Overview

| Component | Stateless | Stateful |
| :---      |     :---: | ---: |
| Button    | ✅        |     |
| FormInput |           | ✅  |
| NameInput |  ✅         |   |
| EmailInput |  ✅         |   |
| PasswordInput |  ✅         |   |
| LoginForm |          |  ✅  |
| Welcome |    ✅      |    |

## Component Tree
+ LoginForm
  * NameInput
  * EmailInput
  * PasswordInput
  * Button

## Advantages
* **Flexibility** - Having an individual component for each attributes(name, email, password) will make our code easy to extend. For instance, if we want to implement validation for each attribute, we can add the validation in the component.
* **Testability** - smaller components are very easy to test. 


