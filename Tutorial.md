# Tutorial

This is a brief tutorial for the use of AGOSUIRPA project to create synthetic UI and logs.

You can use the deployed project with limited resources ([AGOSUIRPA](http://canela.lsi.us.es/agosuirpa/login)), or create your own instance following the *README* guide in the project directory.

## Content
- [Use the application](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#preparation)
    - [Preparations](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#preparation)
        - [Previous requirements](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Previous-requirements)
        - [JSON files for Configuration](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#JSON-files-for-Configuration)
    - [Create new dataset](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Create-new-dataset)
        - [Dataset configuration](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Dataset-configuration)
        - [JSON configuration](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#JSON-configuration)
    - [Configuration wizard](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Configuration-wizard)
        - [Column variability configuration](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Column-variability-configuration)
        - [Screenshot configuration](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Screenshot-configuration)
- [Configure the application](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#preparation)
    - [Resources](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Resources)
    - [New variability functions](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#New-variability-functions)
        - [Create functions](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Create-functions)
        - [Create params for functions](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Create-params-for-functions)

## Use the application
### Preparation

#### Previous requirements

To use the application, you need to create an account:
<p align="center">
  <img src="https://user-images.githubusercontent.com/17122493/167131509-f1420af4-f7e0-48c2-ad36-58d98c270fc7.png" alt="sign-in"/>
</p>

*Figure 1: Sign in form for AGOSUIRPA platform.*

- Use your email as user identification. 
- Create a password.
- Reintroduce the password.

#### JSON files for Configuration

To create a new synthetic dataset, you need the screenshots of the action steps and the configuration JSON files for scenario and column variability. In case you don't have the JSON files, you will need a log of actions associated with the captures, to create these JSON with the assistant.

### Create new dataset
Access the **add experiment** section by clicking on the corresponding button.

<p align="center">
  <img src="https://user-images.githubusercontent.com/17122493/167131580-fd58241f-d2b7-4a31-a897-1f7c5547f586.png" alt="list-experiments"/>
</p>

*Figure 2: List of experiments.*

#### Dataset configuration

First of all, configure the creation of the synthetic dataset:

<p align="center">
  <img src="https://user-images.githubusercontent.com/17122493/167131628-384a5404-d5f3-4856-8c3b-98f789e00281.png" alt="add-form"/>
</p>

*Figure 3: Form to configure the creation of a synthetic dataset.*

In the form you need:
- *Name:* The name you want to give to this experiment.
- *Description:* Optional short description of the experiment.  
- *Seed log:* Optional seed log that is used to generate the rest of the synthetic log rows. TThis is in case you need to use the configuration wizard.
- *Screenshots:* Screenshots that appear in the seed log.
- *Additional scenarios:* In case you want to generate an additional scenario different from the base screenshots, you can select the number of scenarios to create.
- *Scenario Variability configuration:* Creates a set of screenshots based on the originals heavily modified.
- *Log Size:* Number of rows to create based on log balancing and scenario.
- *Percentages for imbalanced logs:* Percentages of the number of cases per variant in the imbalanced logs.
- *Case Variability configuration:* Configuration of user input variability and screens to be generated synthetically.

#### JSON configuration

In case you do not have the configuration JSON, they can be generated with the configuration wizard based on the **Seed log**.

### Configuration wizard

Press the **wizard** button next to the select file for **Scenario Variability configuration** or **Case Variability configuration**.

#### Column variability configuration

if you press the **wizard** button for **Case Variability configuration**, then it will access the activity configuration screen.

<p align="center">
  <img src="https://user-images.githubusercontent.com/17122493/167131670-73118cd3-5f60-4e77-a1c3-5cf9c74ed08b.png" alt="activity-selection"/>
</p>

*Figure 4: Activity selection screen for variability configuration.*

In this screen, you can access to the activity to variate.

<p align="center">
  <img src="configure_params" alt="configure_column_params"/>
</p>

*Figure 5: Column selection for variability configuration.*

<p align="center">
  <img src="https://user-images.githubusercontent.com/17122493/167131713-eef46d80-3f1b-418e-9253-7e7c22932e0d.png" alt="configure_params"/>
</p>

*Figure 6: Configure the functions params of a column variability.*

Once you have accessed the column variability configuration, you can select the row you want to configure, select the variability function, and configure the parameters corresponding to that function.

In case you want to variate the screenshot, you can click on the **Screenshot configuration** button and access to the screen [**Screenshot configuration**](https://github.com/RPA-US/agosuirpa/wiki/Tutorial#Screenshot-configuration).

#### Screenshot configuration

If you press the **wizard** button for **Scenario Variability configuration**, then it will access the selection of activities to configure screenshots.

<p align="center">
  <img src="https://user-images.githubusercontent.com/17122493/167131825-ed543069-20e5-4f70-a457-e61402da3f9c.png" alt="scenario_activity_selection"/>
</p>

*Figure 7: Activity selection screen for scenario configuration.*

Once you have accessed the activity to configure, you access to the **Screenshot configuration**.

<p align="center">
  <img src="https://user-images.githubusercontent.com/17122493/167131863-13fd01d1-a641-4aa9-935e-ed55428d85c9.png" alt="screenshot_dni_short"/>
</p>

*Figure 8: GUI configuration screen to apply variability to screenshots.*

On the screen, you can select the element in the capture that you want to vary, the variability function and the corresponding parameters.
Once you have edited the screenshot, you can see the order of the edits to be made to the image, the image coordinates of the edit and the function to be used. If you wish, you can delete a variability that you have configured.

Not only you can see in descending order the execution of the modifications to be made, but also the specific id of such edition, to be used as a reference in some dependency functions when you want to edit screenshots maintaining consistency between them with the same content. For example, use in capturing the same types of buttons that were used in a previous screenshot, use the same icon among the randomly selected ones by the variability function, etc.

As an additional point, the **screenshot configuration** screen has the same type of configuration for both **Scenario Variability configuration** and **Case Variability configuration**.

## Configure the application

Within the database, there is information that can be added/modified for use in the application, such as:

- *GUIComponent:* The GUI element to change in the screenshot. His content is the path to the image in the **resources** of the backend application.
- *GUIComponent Category:* GUI components classified by type: ImageView, DeleteButton, TextInput, etc.
- *Variability function:* The variability function to be used in the log or user interface to apply variability.
- *Variability function category:* Variability function classified by type: List, Text, Screenshot, APP.
- *Function param:* Parameters used by the variability functions. The param's are dictated by the administrator, and filled in for each use of the functions by the users of the application.
- *Function param category:* Function param classified by type: Text, Number, Font, Interfaz element, list of params.


### Resources

Within the resources of the application, there is a necessary content, such as:

<p align="center">
  <img src="https://user-images.githubusercontent.com/17122493/167131945-2c122bb4-de94-4972-9020-a8fbcd3ee368.png" alt="directorio_resources"/>
</p>

*Figure 9: Content and structure of resources dir in the root directory of the project.*

- *GUIComponent image:* The image element to change in the screenshot.
- *Font:* The font used in the application. By defect 'Roboto-Black.ttf'.
- *Template_experiments:* Directory with 3 experiments precreated, used as a template by new users of the application.

### New variability functions

While for the rest of the elements of the application, it is only necessary to add content to the resources and the database, for the creation of the functions, it is necessary to add content to the backend code of the application.

#### Create functions

To create a new variability function:

<p align="center">
  <img src="https://user-images.githubusercontent.com/17122493/167132103-623675d6-4a50-4b83-b330-885f503e1eb0.png" alt="directorio_plugins"/>
</p>

*Figure 10: Content and structure of plugins dir in the root directory of the project.*

- **.py** file needs to be created in one of the directories within the plugins directory: list, text, app, screenshot.
- In this .py file add the variability function created.

#### Create params for functions

Once the function is added to the backend, it must be registered by function name in the database. The necessary parameters must be created for the function with their respective category and associated function, as well as the order in which the parameters are passed to the function.






