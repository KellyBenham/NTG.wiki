##  **Adding New Users**

1. Go to ODK form location for example: 

   X:\PGB\RSU\odk\forms\rmb\2023\basal_sweep_v3\v1\RMB_Basal_Sweep_v3.xlsx

2. Open excel file and make active the choices tab at the bottom of the window, scroll till you find where all the officers are located:

  <img src="https://github.com/KellyBenham/RMB/assets/129026214/5bac6668-6d1f-46f0-8986-37eb856b8e21"  width="40%" height="40%">

3. Add a new line by right clicking on the row number and selecting add row:

  <img src="https://github.com/KellyBenham/RMB/assets/129026214/f5b9cb68-7b62-4109-9fb9-afddf939b2f5" width="40%" height="40%">

4. Add new name following the naming convention.

5. Save and exit excel.

6. To convert the excel sheet to the required formats open the following online converter using chrome:
  https://getodk.org/xlsform/v1/

  <img src="https://github.com/KellyBenham/RMB/assets/129026214/e180f166-6b7c-456c-bb69-177a636d4fc0" width="50%" height="50%">

7. Upload change excel sheet (.xls) to the webpage by selecting the choose file button and navigate to the location of the file and select open

  <img src="https://github.com/KellyBenham/RMB/assets/129026214/6fa1d4d2-407a-4b46-810a-4957600654bb"  width="50%" height="50%">

<img src="https://github.com/KellyBenham/RMB/assets/129026214/bbc1b097-880d-4e96-b43d-ec8a85da1345"  width="50%" height="50%">

8. Click on the submit button

  <img src="https://github.com/KellyBenham/RMB/assets/129026214/b1de58ac-9425-4dab-9b71-6589de658016"  width="30%" height="30%">

9. Download the Xform (1) and the external choices csv (2)

  <img src="https://github.com/KellyBenham/RMB/assets/129026214/300962c4-9cde-4942-9eab-fdc51256b9d8"  width="40%" height="40%">

10. Get both the csv and html files from your downloaded folder on your C drive and replace them within the required form location

  <img src="https://github.com/KellyBenham/RMB/assets/129026214/98beed18-e736-4c40-82f8-cb2182384ec2"  width="60%" height="60%">

  e.g. X:\PGB\RSU\odk\forms\rmb\2023\basal_sweep_v3\v1\RMB_Basal_Sweep_v3.xlsx

11. Open ODKAggregate and navigate to the Form Management Tab delete most current version of the form.

12. To add the new form select “Add New Form”

  <img src="https://github.com/KellyBenham/RMB/assets/129026214/8c644ddd-04a4-447c-a62d-d9b07f6d7c9a"  width="50%" height="50%">

13. The xml file needs to be added to the Form Definition (xml) (1)

    All other files except the xlsx file then need to be added to the Optional Media file(s) (2)

   <img src="https://github.com/KellyBenham/RMB/assets/129026214/82ab1b2e-2bb1-4e7b-9fbb-0fb99b4a50b7"  width="50%" height="50%">


*****

## **Restart Aggregate Server**

1. Log into remote server pgb-bas 14

2. Open up windows "Services"

3. Find Apache Tomcat 8.3 within the list of names, right click on the name and select restart

4. Open chrome and try and log into the "Aggregate Server"

*****

##  **Updating ODK instances that have already been pushed to ODK Aggregate**

>Ensure you have a complete backup of all ODK files from your mobile device before beginning this process. Location of ODK files once tablet is plugged into the computer: Internal storage\Android\data\org.odk.collect.android

**Step 1: Copy database to viewable/editable location on mobile device**
1. Plug device into computer
2. Locate database called instances.db at the following location
   Internal storage\Android\data\org.odk.collect.android\files\projects\{unique_tag_name}\metadata\instances.db
3. Copy file to \Internal storage\Documents or another folder that enables editing and viewing of the database

**Step 2. Check that your device has the correct ODK form version**

1. Open SQLite Database Editor on your mobile device - install from Play Store if required.

   <img src="https://github.com/KellyBenham/NTG/assets/129026214/d5ddbdcf-86fd-4ed1-bb41-0ae0c625947b"  width="7%" height="7%">

2. To connect to the database using the SQLite Database Editor file explorer to navigate to the location where you have copied the instances.db
3. Using the SQLite Database Editor instances table check the jrFormId and jrVersion fields for the instance(s) you with to revert.
4. Navigate to "Delete Saved Form/Blank Form" within ODK Collect
5. Ensure you have the corresponding form and version on your device.
* If you have the corresponding form on your device move to step 4.
* If NOT complete step 3.

**Step 3: Download corresponding ODK form**

1. Navigate to "Get Blank Form" within ODK Collect
2. If ODK form and version is in list, check the form and select "Get Selected"
3. If the corresponding form is NOT displayed in the list (i.e. no longer in use), contact an ODK Aggregate administrator - **DO NOT PROCEED**

**Step 4: Convert instance status from submitted to completed**

>Step 4  is completed on you mobile device.

1. Using the SQLite Database Editor instances table
2. Once SQLite Database Editor has connected to the instances.db find the instances that require editing
3. Select the observation (row) you wish to convert back to "Finalised" for editing (green highlight).

  <img src="https://github.com/KellyBenham/NTG/assets/129026214/dfad07f5-c135-4ea1-911a-ab1dc3f64a0c"  width="35%" height="35%">

4. Press the three dots on the top right corner of the app and select edit.
5. Navigate to the "status" field and change "submitted" to "complete". Important: "complete" No Capitals, NO white spaces.

<img src="https://github.com/KellyBenham/NTG/assets/129026214/7da55c57-8ab5-4395-8ff4-16c86179b1ac"  width="20%" height="20%">

6. Save the edit

>These next two tasks are completed on your computer.

7. Once all instances have had the status changed, plug device back into the computer if its been taken out and navigate to the location of the modified  database (instances.db) and copy the database.
8. Navigate to the folder that the original database is stored at the following location:
   
   Internal storage\Android\data\org.odk.collect.android\files\projects\{unique_tag_name}\metadata\
  
   And then replace the database (instances.db) with the edited version.

   _Note: After replacing the instances.db file it looks like it that it disappears out of the folder, however if you unplug your device and replug into the computer it will appear in the folder again_

>Task 9 is completed on you mobile device.

9. Open ODK collect, navigate to "Edit Saved Form", your instance should now be able to be edited, saved and "finalised".

   <ins>**Important: Do NOT attempted to push updated instances to ODK Aggregate until the next step has been completed.**</ins>

**Step 5: Request Convert instance status from submitted to completed**
1. Email an ODK administrator a request to delete observations form ODK Aggregate.
2. Provide a list of the instances you want deleted. Will need to include at least the name of the property or district, the site and the start date of the survey.

![tempsnip](https://github.com/KellyBenham/NTG/assets/129026214/70363f21-3cb2-4e3a-9c8b-2eca05c00812)


3. Once completed you will receive an email stating the completion of the task.

**Step 6: Resend corrected instance to ODK Aggregate**
1. Navigate to "Send Finalised Form" within ODK Collect
2. Make all necessary changes required
3. Check box the edited form, and hit "Send Selected"
4. Confirm that the edited form is displaying within ODK Aggregate


***
