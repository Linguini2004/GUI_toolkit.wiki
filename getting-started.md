In order to make a GUI with the toolkit you will need to follow the following steps to get started.

1. Make sure that you have the appropriate files in your project folder

2. Import App and create a class based off of it

3. Within this class, create a _build_ method:

```python
from app import App

class Example(App):
    def build(self):
        pass
```

4. Within this method, set the _screen_width_ and _screen_height_ attributes
NOTE: Due to an error in the program, the resolution of the screen is locked to 400, 600 but this will be fixed soon

5. For a basic single layout interface, create a layout by first importing the layout type and then within the _build_ method, create an object using the layout class as a variable
NOTE: The only available layout at this time is the _BoxLayout_

6. Once you have done this return the layout you have created:

```python
from app import App
from Layouts.Box_Layout import BoxLayout

class Example(App):
    def build(self):
        self.screen_width = 400
        self.screen_height = 600

        my_layout = BoxLayout()
        
        return my_layout     

```

7. The last step to successfully run your interface is to create a ___name__ == "__main__"_ if statement. Within this, create an object using the above class and call the _run_ method on this object:


```python
from app import App
from Layouts.Box_Layout import BoxLayout

class Example(App):
    def build(self):
        self.screen_width = 400
        self.screen_height = 600

        my_layout = BoxLayout()
        
        return my_layout     

if __name__ == "__main__":
    application = My_App()
    application.run()
```

Of course you will want to add widgets to your layout and potentially even additional layouts in the various layout configurations. This will be explained in upcoming wiki posts but can also be seen in the _Test_Programs_ directory where there are numerous programs that illustrate the capabilities of the toolkit.
