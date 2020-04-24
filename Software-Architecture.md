# Implementation Details

## Use Case Diagram

![Picture1](https://user-images.githubusercontent.com/33552991/80238549-8d0d7400-8656-11ea-8ed7-9f91568bfc60.png)

There are two main actors for the use case diagram from a functionality point of view: The user and the device. 

The user can browse for the desired file location which would act as the source file for images to import to the solution. The user can also search for the file directory, which inherits the same functionality (generalisation). Doing either of these will list the images present in the file into the image pane section of the solution. Optionally, the user can sort this list of images, doing so will require the device to check the images’ metadata contents. The user can optionally remove an image from this list. 

The user can also browse for a class which, again, inherits from the ‘browse for file’ use case. Doing so includes listing the classes in the class pane, which further is inherited from the ‘Images listed in file pane use-case’. These classes can then be sorted which again is inherited from the files/ images being sorted. The classes optionally extend and can be removed from the listing. Like before, the user can then optionally remove this from the listing. 
The user can also browse for a previously annotated image, this also inherited from the ‘browse for file’ class, and includes the image being displayed which requires the device to be able to read the image. 

If this is not the case, if an image is selected by the user, then this includes it being displayed. From here, the user can then optionally start annotating the image. In order to do this, a shape tool must be selected (hence being included). The image can then be optionally annotated by the user. Upon being annotated, the user can then edit an annotation (moving it, copying, pasting, re-sizing etc) or they can optionally delete an annotation. 
With the image annotated, this can then be manually saved by the user, or alternatively, it is automatically saved every minute, which is a generalisation of the user manually saving it. Saving the annotated image will include it being saved to the device as a “.annotation” file. 

## Class Diagram

![Picture2](https://user-images.githubusercontent.com/33552991/80238736-d78ef080-8656-11ea-9de8-e62ec0d1d648.png)

Our classes for the solution will follow the methodology of a Model View Controller model, with the classes of ‘LabellerModel’ being the model class, ‘UI’ being the view class and the ‘Labeller’ being the controller. There are further classes to allow for the full functionality in the solution as set out in the design brief. 

The classes QGraphicsScene, QGraphicsRectItem, QProxyStyle, QMainWindow and QObject are all classes available through the Qt software and as a result, have been included in the diagram as some of our classes inherit from them.

ImageEditor and CustomResizer both inherit from QGraphicsScene to allow us to manipulate and manage 2D graphic items. 

The ImageEditor has an aggregate relationship with the Labeller with 1 ImageEditor a part of 1 labeller, and 1 Labeller a part of 0 to 1 ImageEditor(s).

The CustomResizer is what allows for the different shapes to be made in the software as they are the points used to mark out annotations. As a result, CustomResizer and ImageEditor have a unidirectional association with 1 CustomResizer to 1 ImageEditor, but 1 ImageEditor to many CustomResizer classes. 

The HandleItem class is what allows for these individual points to be manipulated; it has an aggregate relationship with the CustomResizer class with 1 CustomResizer to 1 or many HandleItem classes and 1 to 1 relationship vice versa. 

The DarkStyle class handles the ‘dark mode’ design of the UI, a class has been used to ensure that this is unanimous no matter which platform the solution is on. It has a directed association in a 1 to 1 relationship with the UI class. 

The Labeller inherits from the QMainWindow to allow for the application to run in the main window. The Labeller has a directed association with the LabellerModel which manipulates any data in a 1 to 1 relationship. 

The Labeller also renders any elements for the UI in a unidirectional association, with a multiplicity of 1 to 1 both ways. 

Unlike the Labeller and LabellerModel, the UI does not inherit classes from Qt as UI is already setup by Qt by default using the QML (Qt Mark-up Language).
The UI sends requests from the user to the Labeller is a unidirectional association in a 1 to 1 relationship.

The UI also displays the LabellerModel, again in a unidirectional relationship with the multiplicity both ways being 1 to 1. 

The LabellerModel inherits from the QObject class allowing for full object-oriented use in Qt. 
The class AutoSaveThread also inherits from QObject. It has a directed association with the Labeller class in a one to one relationship. Its’ function is to handle the aspect of auto-saving. 
StringDateHash will be a hash table for all the file contents for an annotated/ unannotated image and classes. A hash table has been chosen due to searching a hash table only having a complexity of O(1). 

The class StringDateHash is a part of the LabellerModel in an aggregate relationship, 1 StringDateHash class being a part of 1 LabellerModel, and 1 LabellerModel having 0 to 1 StringDateHash classes. 

Finally, the HashNode class handles the hash lookups for the hash table. It has a directed association with the StringDateHash class, with 1 StringDateHash class to 1 to many HashNode classes, and 1 to 1 vice versa.

## Component Diagram

![Picture3](https://user-images.githubusercontent.com/33552991/80238811-fc836380-8656-11ea-9a75-ade1ccbb5370.png)

There are three main components to the system, as mentioned in the class diagram, these being the UI, Labeller and LabellerModel. These all form as part of the Model View Controller methodology. As a result, I have modelled the system into these components with the more coupled of the classes being coupled together in the same component. 

The view is what’s rendered to the user in the form of the UI. This requires input from the user in order to operate the remainder of the system. The UI is also dependent on the DarkStyle component for its’ styling. 

All requests or actions performed are sent from the view/ UI to the controller. This is then handled by the labeller which has two dependents, the AutoSaveThread and the ImageEditor. The ImageEditor needs points in order to annotate the image which is provided by the CustomResizer, which itself is dependent on the HandleItem component. As these are all coupled strongly together, they all form as part in the same subsystem. 

The Model is the next subsystem, with the main component, ‘LabellerModel’. The LabellerModel receives updates from the Labeller directly in order to function and sends updates back to it in order to properly render the UI. The LabellerModel is dependent on the StringDateHash and needs files which are provided by this component. The StringDateHash component is dependent on the HashNode component in order to function properly as a hash table.

## State Diagram

![Picture4](https://user-images.githubusercontent.com/33552991/80238907-2d639880-8657-11ea-83a7-09a0db203866.png)

The diagram starts off when the program is first opened by the user. At first, the system would be deemed as being idle as the user hasn’t done anything to operate the system.
From here, the user can either browse for images (by file), browse classes or for previously annotated images. All of this check if the file is compatible, if not then the system will return to an idle state. 

In the case of images and classes being browsed, the output is displayed in the corresponding list state, and then can be optionally sorted. The class list doesn’t display an image so this will then return to an idle state. 

The annotation file is loaded and then the image is opened which is the next main state, the “Image Opened” state. When an image is selected by the user, this is also progressed to this state. 

From here, the user can change the shape tool for the image annotation, or the image can be annotated by the user. If the annotation is made, it can then self-return to this state should the user make another annotation of the same type. Should a request be made by the user to clear the image, it is done so and the system is returned to the image opened state. 
Alternatively, the annotation can be saved, resulting in a yes or no decision which either returns back to image opened state or is saved to the device. This can then be optionally then saved to a class, which either saves to a class, or it returns to the end point of the state diagram. 

## Sequence Diagram

### Sequence Diagram 1

![Picture5](https://user-images.githubusercontent.com/33552991/80239140-96e3a700-8657-11ea-987b-d1535fb2a8b1.png)

The user is the only actor in this sequence as we are no longer looking at the program from a functionality standpoint but a behavioural one. This applies for the remaining use-cases too.
The user will search for the desired file by interacting with the UI. The UI class will then forward this file request to the labeller where it will self-call to ensure that the file requested is valid (IE. no syntax mistakes). 

A request to get the file is then forwarded to the LabellerModel before it enters into an alternative block.
 
Provided that the file does exist and can be found, then the LabellerModel will return the file back to the Labeller, then the UI where the file name is then displayed and listed in the file pane.

If optionally the user wishes to order the files, then a further alt block is entered into where the LabellerModel requests order to the Hash class. With the Hash class active, the function getOrder() is called where the Hash class will self-call to find the correct has values in the hash table, where it will then return them. Normal procedure is then followed from there. 
If the file entered does not exist, then an error is returned back from the LabellerModel to the Labeller, back to the UI where an appropriate error message will be displayed.

### Sequence Diagram 2

![Picture6](https://user-images.githubusercontent.com/33552991/80239236-c692af00-8657-11ea-8957-1324326ddc0c.png)

Like before, the user searches for an image by interacting with the UI, this request is then sent to the Labeller. Labeller ensures that the request is valid and then forwards the request to the LabellerModel. 

The LabellerModel then requests for the searched image through the StringDateHash class (which is a hash table), if the image can be found, then the image is returned through and then finally displayed to the user. 

Else, if the image can’t be found in the hash table, then an error is returned and further displayed to the user. 

### Sequence Diagram 3

![Picture7](https://user-images.githubusercontent.com/33552991/80239292-e033f680-8657-11ea-9e2e-7539dec5adc1.png)

The user requests to sort a list by interacting the UI, with this request being sent to the Labeller. 

Provided that the sort request is for a list with values, then this request is forwarded to the LabellerModel and thus the StringDateHash where a MergeSort is performed on the list of values. 
The order obtained from this is then passed back to the labeller and displayed to the UI to show the user. 

Alternatively, if the listing in the pane was empty, then no sort occurs, and the user is informed of this via an appropriate error message. 


