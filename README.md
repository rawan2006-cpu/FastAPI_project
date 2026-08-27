# FastAPI_project
The project allows for uploading 

2 branches one is the branch that has the project itself (rawan2006-cpu-patch-1)
and the other is the main branch

https://drive.google.com/file/d/1tkLmnvAlT6C5ozKzCEfozWapiWaJ3F2K/view?usp=sharing
------>Link to the AWS_P1.io file 

https://drive.google.com/file/d/1cVWVFZA5jznn2xynwD_eAJuTkgZ6V5ou/view?usp=sharing

------>Link to the project_overview.io file

----------------------------------------------------------------------------------------
https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#VpcDetails:VpcId=vpc-058ef5985bcdda940

Link for the aws VPC and you can see the other services attached if you scroll down

-----------------------------------------------------------------------------------------
Instructions for opening the project in the [rawan2006-cpu-patch-1] branch:
1. uv run .\main.py in the terminal after being activated (.venv)
     - in the fastapi page first login, you should only type for the user to be your email and the password and for the first box to have password as type
     -  let the other boxes be empty
     -  scroll up to the authenticate button and type the credentials you provided above and you can leave the others empty
     -  go to the feed and then execute
       
2. uv run streamlit run frontend.py (for the frontend page)
     - after the first step 

-----------------------------------------------------------------------------------------
Backend Framework: Built with FastAPI (app/app.py), utilizing asynchronous routes for handling endpoints such as user authentication, file uploads, feed fetching, and post deletions.

Database & ORM: Uses SQLite via SQLAlchemy with aiosqlite (app/db.py) to manage asynchronous database operations. Custom GUID field handling ensures smooth UUID storage across models.

Authentication: Integrates FastAPI Users (app/users.py) to handle JWT-based authentication, user registration, user management, and route protection.

Media Storage & Processing: Integrated with ImageKit (app/images.py) for uploading and hosting media files (images and videos) and dynamically transforming URLs for overlays and sizing.

Frontend UI: Powered by Streamlit (frontend.py), offering an interactive user interface with pages for user login/signup, media uploads with captions, and an dynamic feed displaying posts and text overlays.

------------------------------------------------------------------------------------------





