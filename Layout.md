# Table of Contents

* [Layout](#layout)
* [UI Entities](#user-interface-entities)
* [Persistence](#layout-persistence)
  * [Saving Layout to a File](#saving-layout-to-a-file-marshalling)
  * [Loading Layout from a File](#loading-layout-from-a-file-unmarshalling)


***

# Layout #
Since each experiment is different, there is the need to easily change both how the Ground Station looks and what information is displayed to the user.
A layout is what tells the Ground Station how data should be displayed in the GUI.

Currently, the Singleton Pattern is used to store all this data in a POJO class (*Layout.java*). Since it's main use is to represent and store data, it's not supposed to hold any complex behavior.

The following is what the State Pane Properties class looks like:

```java
public class StatePaneProperties {

    private boolean enabled;

    private List<Segment> segments;

    public boolean isEnabled() {
        return enabled;
    }

    public void setEnabled(boolean enabled) {
        this.enabled = enabled;
    }

    public List<Segment> getSegments() {
        return segments;
    }

    public Segment findSegmentByTitle(String title) {
        for (Segment segment : segments) {
            if (segment.getName().equals(title)) return segment;
        }

        return null;
    }

    public void setSegments(List<Segment> segments) {
        this.segments = segments;
    }
}
```

In order to organize information, many POJO classes were created, forming a tree of configuration classes. This makes it pretty useful later on when saving/load layouts to/from a file.

At anytime during the life cycle of the application, layout data can be changed. The only instance of the current layout is inside the *MainController.java* class. To access it, just use the `getLayout()` method.

## User Interface Entities ##
In order to store information about States, Charts, Segments, etc, an interface was created (*UIEntity.java*). Even tough it's not associated with any behavior, it's used to represent an Object/Entity that can be displayed in the GUI (for example, in TreeViews, Lists, etc).

Two other classes had to be created to represent Sensors and Variables (*SensorDTO.java* and *VarDTO.java*). They are both Data Transfer Objects and should be used only as such. Even though there are already classes for sensors and variables, they hold too much business logic that should not be displayed in the GUI. Besides, storing instances of *Sensor.java* and *Var.java* would make layout files incredibly long and make stored data redundant. The only information that needs to be stored in the layout are sensor and variable names. So, when loading a layout, to load a given variable from a sensor, the application has to go through all sensors, find the one that it belongs, and then look through all variables inside that sensor.

The only *con* of this approach is that sensor names are treated as unique ID's. And such, there should not be two sensors with the same name, as well as two variables with equal data name, inside the same sensor.


***


## Layout Persistence ##
The Ground Station uses the [Jackson FasterXML](https://github.com/FasterXML/jackson) API to store/read layout information. Even though many file formats are supported in this API, the Ground Station only uses JSON.

The class responsible for handling the configuration file is *ConfigHandler.java*.

### Saving Layout to a File (Marshalling) ###
The piece of code responsible for marshalling the layout
```java
ObjectMapper mapper = new ObjectMapper();
mapper.enable(SerializationFeature.INDENT_OUTPUT);

Layout pojo = MainController.getInstance().getLayout();

String layoutName = pojo.getExperimentName();

if (layoutName.isEmpty()) {
    throw new IllegalArgumentException("Illegal layout name. File could not be created");
}

String filePath = LAYOUT_ROOT_FOLDER_PATH + layoutName + ".json";

mapper.writeValue(new File(filePath), pojo);
```

First, it gets the current layout from the MainController. After doing some simple filename validation, it uses an ObjectMapper to map the Layout instance to a file. The Jackson's API takes care of all the serialization.

### Loading Layout from a file (Unmarshalling) ###
The unmarshall process is the opposite of the one described above. Since the API takes care of all the de-serialization, we only have to worry if the user selects a valid file. Afterwards, a POJO class is created with the information from the file and the Layout field from the MainController is updated.

```java
ObjectMapper objectMapper = new ObjectMapper();

Layout configuration = objectMapper.readValue(configFile, Layout.class);

MainController.getInstance().setLayout(configuration);
```
