# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open Autodesk Fusion 360, create a new Hybrid Design and select the XY plane. Click Create Sketch to enter the sketch environment.<img width="1920" height="886" alt="Screenshot (233)" src="https://github.com/user-attachments/assets/093f45ef-7178-4724-ba36-526b9337f17c" />

2. Select the Line tool and draw the initial outer profile of the base plate using connected horizontal, vertical and slanting lines.
3. Apply the dimensions 15.98 mm for the top horizontal portion, 30.30 mm for the middle vertical portion and 25 mm for the centreline reference.
4. Complete the remaining outer profile by applying the dimensions 14.10 mm, 17.60 mm, 22 mm and 20 mm as shown in the sketch.<img width="1920" height="888" alt="Screenshot (236)" src="https://github.com/user-attachments/assets/7deb7e30-971d-4109-8ded-43092d43fc36" />

5. Select the Circle tool and draw the remaining circular profiles on the base plate. Apply the diameters and positions shown in the screenshots, including Ø17 mm and Ø10 mm.
6. Apply the required dimensions and constraints to complete the base plate sketch. Click Finish Sketch.<img width="1920" height="885" alt="Screenshot (240)" src="https://github.com/user-attachments/assets/773e7932-5254-4e92-aa22-fe5e941dec90" />

7. Select the required profile and choose Extrude from the Solid menu. Enter an extrusion distance of 3 mm and select New Component.<img width="1920" height="882" alt="Screenshot (242)" src="https://github.com/user-attachments/assets/e3d847b2-0287-4d3e-a4a5-a833cd82655d" />

8. Select Create → Spur Gear from the Utilities/Add-ins menu. Set the standard to Metric, pressure angle to 14.5°, module to 1.125 and number of teeth to 24. Also set the backlash to 0 mm, root fillet radius to 0.1 mm, gear thickness to 3 mm and hole diameter to 3 mm. Click OK to generate the spur gear.<img width="309" height="600" alt="Screenshot (243)" src="https://github.com/user-attachments/assets/425bda65-05d4-44df-a87d-101e5cb738df" /><img width="1920" height="880" alt="Screenshot (244)" src="https://github.com/user-attachments/assets/c813f584-00bf-4cd4-b457-7c81333656d3" />

9. Select the surface of the spur gear and choose Create Sketch. Draw the extended part of the spur gear using the required dimensions. Click Finish Sketch.
10. Create a new sketch on the XY plane. Draw two circles of diameters 3 mm and 7 mm respectively, and repeat the process on the right side. Connect them using two parallel lines with a distance of 3 mm between them to form the first connecting link.
11. Apply a centre-to-centre distance of 31 mm. Complete the sketch and click Finish Sketch.<img width="1920" height="884" alt="Screenshot (245)" src="https://github.com/user-attachments/assets/e953090f-33ee-4f86-aebf-9cbed601c712" />

12. Select the required five profiles and use Extrude. Enter a distance of 3 mm and select New Component to create the required component.<img width="1920" height="880" alt="Screenshot (248)" src="https://github.com/user-attachments/assets/89508693-b1b8-4daa-8226-92f72260c538" />

13. Create a new sketch and draw a slot of diameter 10 mm. Draw two circles of diameter 3 mm each at the centres of the slot. Apply the angle of 157.7°, length of 34.39 mm and offset of 1.95 mm as shown in the screenshot.<img width="1920" height="889" alt="Screenshot (250)" src="https://github.com/user-attachments/assets/a73ae1f6-444a-4b56-a75a-3886f4ba513a" />

14. Complete the sketch using the required dimensions and constraints. Click Finish Sketch and extrude the required profiles by 3 mm using the New Component option.
15. Copy and paste the components so that there are two components of each sketch except the base plate.<img width="1920" height="883" alt="Screenshot (251)" src="https://github.com/user-attachments/assets/8410f9c0-e3b1-4d69-82e6-a06c2ad900c2" />

16. Arrange all the created components using Move/Copy and select Assemble → Joint to connect the components. Choose the appropriate joint origins and use Revolute Joint for the rotating connections.<img width="1920" height="899" alt="Screenshot (252)" src="https://github.com/user-attachments/assets/68e99fb7-1730-4536-98dd-317556ad5501" />

17. Repeat the Revolute Joint operation for the remaining connecting links and gears.
18. Select the required Revolute Joints and choose Edit Joint Limits. Set the maximum angle to 40° to restrict the movement of the components.<img width="1920" height="888" alt="Screenshot (256)" src="https://github.com/user-attachments/assets/551ac679-85b6-4fe5-bc96-a7d93b93f37d" />

19. Repeat the joint-limit operation for the remaining rotating connections and check the movement of the complete assembly.
20. Check the final assembly in the isometric view and save the completed design.

## RESULT:
<img width="1243" height="748" alt="Screenshot 2026-11-23 192720" src="https://github.com/user-attachments/assets/7927c274-a135-45cd-9316-50949aeeb421" />

## OUTPUT:
Thus, the given sketch has been created successfully
