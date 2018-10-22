# Process of Designing Laptop Stand in Autodesk 360:
### AutoDesk 360 is a CAM program from 3D modeling and manufacturing. In this case I followed a video with steps on creating a laptop stand to be laser cut.
## Step 1: The legs
The leg started using the line tool and creating a rough shape of what we wanted our laptop stand legs to look like. After the shape was made it was constrained to the specific requirements needed. After being constrained, we extruded it to the material width (A constraint we set within the settings.) Once the leg was extruded and fileted properly, we then copied the component and pasted it as a new component and then offset them apart by using the joint tool from the assemble drop down, selecting a face to assemble it from. We then changed the parameters to inches for the set distance between legs
## LEG
![leg](https://raw.githubusercontent.com/bneibarg/Laptop-Stand/master/leg.png)
## Step 2: The top
The top was started by creating a sketch off the top face of the legs. Then using the project tool and selecting the other legs topward face as well. After that we created a rectangle and made it parallelel to the cut angle and fileted part of the leg and then set the parameters of the top to be the desired distance to fit on the legs. Once the rectangle was created and constrained We set construction lines across the whole things and selected the parts we wanted to extrude, which was every part minus the slots that the legs would insert into the top, allowing easy construction.
## TOP
![top](https://raw.githubusercontent.com/bneibarg/Laptop-Stand/master/top.png)
## Step 3: The Supports
The supports were made by creating an offset plane from the front surface of the legs that we can start our sketch on. The offset planes was first constraint to fit the size required then a rectangle sketch was created across both legs.Then all faces were selected except for one rectangle on each face, allowing us to create a cut out when extruded. After being extruded, the cut outs were shaped with the filet tool to fit properly into the stand. This process was then repeated to another offset plane farther back, creating a second support.
## SUPPORT
![support](https://raw.githubusercontent.com/bneibarg/Laptop-Stand/master/support.png)
## The final product:
This is the final product, which will require a couple steps listed in another page, that will be laser cutted and then assembled.
# Laptop Stand:
![stand](https://raw.githubusercontent.com/bneibarg/Laptop-Stand/master/stand.png)

