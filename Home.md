# Project Status as of 10 November 2021
| Epic | Backend | Frontend | UX | UI | Beta Release Readiness |
|:--|:--|:--|:--|:--|:--|
| Epic 1 Tradesperson Sign up/Sign in | 100% | 100% | 100% | 100% | 100% | 
| Epic 2 Job Management | 100% | 100% | 100% | 100% | 100% |   
| Epic 3 Inventory Management | 100% | 100% | 100% | 100% | 100% |   

# Summary of Beta Version Success Criteria

* [CONDITIONAL] Beta Version Success Criteria 1 New tradie sign up
* [PASS] Beta Version Success Criteria 2 Tradie sign in
* [CONDITIONAL] Beta Version Success Criteria 3 Landing page after sign in
* [CONDITIONAL] Beta Version Success Criteria 4 Accessing the menu after signing in
* [FAIL] Beta Version Success Criteria 5 Create new customer
* [PASS] Beta Version Success Criteria 6 View all customers
* [PASS] Beta Version Success Criteria 7 Create new inventory
* [PASS] Beta Version Success Criteria 8 View all inventories
* [CONDITIONAL] Beta Version Success Criteria 9 Create new job
* [PASS] Beta Version Success Criteria 10 View all jobs

# End-to-end Process Flow

## 1. A new user signs up. 
_**Status: [Conditional]** Add some proper exception message when signup is unsuccessful._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/139569266-fe228723-dfc8-41e3-ba75-d725b8dc1c39.png" width=35% height=35%>

## 2. Signing in to the app.  
URL: https://www.taskstech.com <br/>
Username: trade@abc.com <br/>
Password: abc <br/>
_**Status: [Pass]** Successfully logged in._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/139569283-6956eaf2-82c4-4e1e-b250-58cb2a35e266.png" width=35% height=35%>

## 3. Landing page after signing in. 
_**Status: [Conditional]** It appears the page may require some UI touches as it does not say what the page is about._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/139569490-99500f1f-508e-4b56-87af-8335adc04847.png" width=35% height=35%>

## 4. Accessing the menu after signing in. 
_**Status: [Conditional]** We may need to remove either the LEFT or RIGHT button and rename it as Menu or something._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/139569522-fd679636-e47a-4bd6-a468-f61366f7fb3f.png" width=35% height=35%>

## 5. To start the process, I will create a new customer if not yet existing. 
_**Status: [Fail]** Creation of new customer is not showing up on the page._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/139569691-6d645cd9-3928-4b1f-b931-083aa8175e60.png" width=35% height=35%>

## 6. Viewing all customers. 
_**Status: [Pass]** Viewing of all customers is not showing up on the page._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/139569795-45256746-c80f-4152-bc60-e16eaff28a14.png" width=35% height=35%>

## 7. I will start purchasing the materials for the job hence the creation of new inventory entries. 
_**Status: [Pass]** Inventory addition is working as expected._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/139569840-2c1d00aa-e6f6-4fe8-b123-0f86fd8bfe43.png" width=35% height=35%>
<img src="https://user-images.githubusercontent.com/7553347/139569877-c0cdc949-9f3b-471f-8ab8-502acc2608fc.png" width=35% height=35%>

## 8. Check if new inventory items are actually added.
_**Status: [Pass]** Inventory entries are showing up when viewing all inventories and details of each entry are shown as well._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/139570101-11ed002a-9505-4489-99a5-4d3cfef6c37f.png" width=35% height=35%>
<img src="https://user-images.githubusercontent.com/7553347/139629037-243d17d2-f6ad-4428-9052-8df440797b94.png" width=35% height=35%>

## 9. Create new job.
_**Status: [Conditional]** Job creation is working now. I can see customer names in the dropdown list. Perhaps instead of Tradesperson ID, just replace the field with 'Assignee' showing the currently assigned tradesperson name. A message to say job is created successfully will be good then redirect automatically to view all jobs._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/140187690-c32feb31-7820-4d30-8d0a-c63c71d3dd0c.png" width=35% height=35%>

## 10. View all jobs
_**Status: [Pass]** It appears viewing all jobs is working as expected including the associated work diaries. The filters showing COMPLETED and ACTIVE JOBS are working as well._ <br/>
<img src="https://user-images.githubusercontent.com/7553347/139570732-c6ded43f-47d8-4195-8d42-3e5191701e0c.png" width=35% height=35%>
<img src="https://user-images.githubusercontent.com/7553347/139570763-93ee4248-b01e-4a52-93bd-385def148396.png" width=35% height=35%>
