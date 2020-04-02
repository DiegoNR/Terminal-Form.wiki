# Terminal-Form Wiki

This is a simple header file that simplifies making forms with c++ through the terminal.

# Getting started

First add the file and the dependencies to your project.

```
#include <vector>
#include <string>
#include "form.h"
```
Then create an instance of the class **"Form"**.

```
Form test;
```

Then create a vector with all the questions that the form will have.

```
std::vector <std::string> exampleForm ={
    "How's it going?",
    "Do you like programming"
};
```
And finally invoke the method **"Ask"**. This method takes as parameter a vector.

```
test.Ask(exampleForm);
```
The final code should look like this.

```
#include <string>
#include <vector>
#include "form.h"

int main(){

  Form test;

  std::vector <std::string> exampleform ={
    "Hey, How's it going?",
    "Do you like programming?"
}

  test.Ask(exampleForm);

  return 0;
}
```



