### Intro
This is run book outlines information required and how to get them for Application to authenticate a client/tenant with Microsoft. 

We need 4 things:
1. Primary domain: `eg. 26cfkx.onmicrosoft.com`
2. Tenant ID (GUID): `eg. abf988bf-86f1-41af-91ab-2d7cd011db46`
3. Client Id: `eg. 11e9b4c5-eb08-462c-9d97-ac6a9fbd44c0`
4. Client Secret `eg. hyw7Q~7o5yS3r3lIDPyWb7NyDvTFVoDvGhnID`
5. API permissions including CallRecords.Read.All and optionally OnlineMeetings.Read.All (for transcripts/recordings)

### Details
#### 1. We begin by logging into Microsoft Azure Portal with Admin credentials (link: https://portal.azure.com/).
<img width="600" alt="Microsoft Azure Portal" src="https://user-images.githubusercontent.com/40547999/155436489-63ec37a3-63dd-4b2b-bc21-a69c31af0954.png">

#### 2. Click on Azure Active Directory 
<img width="600" alt="Azure Active Directory" src="https://user-images.githubusercontent.com/40547999/155436917-7667a7ff-647b-4b4d-b509-2d825b4e7f9a.png">

#### 3. Note Primary Domain value. This is 1st of 4 things.
<img width="600" alt="Primary Domain value" src="https://user-images.githubusercontent.com/40547999/155437113-237a97a3-2a42-458e-aadd-5c3bad42b8d7.png">

#### 4. Click on App Registrations (present in left sidebar)
<img width="500" alt="App Registrations" src="https://user-images.githubusercontent.com/40547999/155437601-30039de1-33c7-41f2-b6e5-a00390735ef7.png">

#### 5. Register Application
<img width="600" alt="Screen Shot 2022-02-23 at 11 21 21 PM" src="https://user-images.githubusercontent.com/40547999/155477260-05e9067f-d8d7-49ec-a077-421ec2250245.png">


#### 6. Note Application (client) ID value. This is 2nd of 4 things.
<img width="600" alt="Application (client) ID value" src="https://user-images.githubusercontent.com/40547999/155438363-edf15632-6f1c-40c7-87ff-1f054a7693bc.png">

#### 7. Click on Certificates & secrets (present in left sidebar)
<img width="600" alt="Certificates & secrets" src="https://user-images.githubusercontent.com/40547999/155439076-64577382-27d9-4b94-8ca7-dcf017637889.png">

#### 8. Click on New Client Secret, Add a secret by giving it a description and expiry range
<img width="600" alt="New Client Secret" src="https://user-images.githubusercontent.com/40547999/155439517-d59d370f-bb3e-4d40-ac66-390d85342696.png">

#### 9. Note the value of the Client secret. This is 3rd of 4 things.
<img width="600" alt="Client secret" src="https://user-images.githubusercontent.com/40547999/155439665-55af29ba-7e5a-4efd-989c-0590c0f75e54.png">

#### 10. Now we need to give adequate permission to our App. Click on the API permissions (present in the left sidebar)
<img width="600" alt="API permissions" src="https://user-images.githubusercontent.com/40547999/155440051-1bae095f-c16a-4eb7-a331-50e53874ca7b.png">

#### 11. Click on Add a permission (present under "Configured permissions")
<img width="600" alt="Add a permission" src="https://user-images.githubusercontent.com/40547999/155446082-48926380-9db2-456b-a3f3-557278d0deed.png">

#### 12. Select "Microsoft Graph"
<img width="600" alt="Select Microsoft Graph" src="https://user-images.githubusercontent.com/40547999/155446201-c389234d-857b-4500-a9a0-5c84ba35cbba.png">

#### 13. Now select "Application permissions"
<img width="600" alt="Application permissions" src="https://user-images.githubusercontent.com/40547999/155446329-07d0f9d4-7bce-40c5-955a-475e7e1b21f7.png">

#### 14. Search for "user" and select the following entries in the list
<img width="600" alt="Permission for user" src="https://user-images.githubusercontent.com/40547999/155470809-695a466f-8424-4761-8275-75ca7c611ba3.png">

#### 15. Search for "mail" and Select all entries in the list.
<img width="600" alt="Permissions for mail" src="https://user-images.githubusercontent.com/40547999/155446505-d5da3a53-bbd6-4028-a488-f7816e8c0d4a.png">

#### 16. Search for "calendars" and select all entries in the list
<img width="600" alt="Permissions for calendars" src="https://user-images.githubusercontent.com/40547999/155446634-1f39a447-ff4f-4555-92f0-101fa80f057c.png">

#### 17. Search for "callrecords". Expand CallRecords. Tick CallRecords.Read.All.

#### 18. Now click on "Add permissions", this will add all the permissions but their status is still inactive.
<img width="600" alt="Add permissions" src="https://user-images.githubusercontent.com/40547999/155446810-8938087a-4238-4886-a9a5-594834a95126.png">

#### 19. Finally, click on "Grant admin consent for <org>" to grant all the permissions to the App
<img width="600" alt="Grant admin consent" src="https://user-images.githubusercontent.com/40547999/155446916-d496182b-7645-4714-94d3-a6f88e7f52cc.png">

#### 20. Click Yes in the pop-up
<img width="600" alt="Yes grant admin access" src="https://user-images.githubusercontent.com/40547999/155447300-ad543b1c-8ec5-4267-ac3a-e559ce971db8.png">

#### 21. Look for green ticks. This the 4 out of 4 things to be done.
<img width="600" alt="Look for green ticks" src="https://user-images.githubusercontent.com/40547999/155452457-f8b93fe0-93a2-47ce-b597-bfd23aa09b76.png">

#### 22. Congrats! You are all done. Give yourself a pat on the back.









Welcome to the dhruv-teams-integration wiki!
