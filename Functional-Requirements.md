### How to read this document

- fixed-width text refers to a URL endpoint (e.g. `/login/` - &gt; `http://gitsubmit.com/login`)
- fixed-width text that start with `api:` refers to an API endpoint (e.g. `api:/login` -&gt; `http://api.gitsubmit.com/login`)
- **Bold text** is subject to review
- _Italicized_ text refers to an HTTP method (e.g. _GET_, _POST_, _PUT_, _DELETE_)
 - if there is no method, assume _GET_
 - for _POST_ or _PUT_, required data to be submitted will be in {curly brackets} in pseudo-json style (e.g. _POST_ `api:/person` {fname:&lt;str&gt;})


# Overview

GitSubmit is a web-based git hosting tool that provides academic features for professors and students, in order to promote git usage in the classroom.

# Requirements
## Basic / User Requirements

1. GitSubmit shall support three types of users: students, teachers, **and administrators**
1. GitSubmit shall support basic login and sign-ups
 - login at `/login/` and _POST_ `api:/login/` {username: &lt;str&gt;, password: &lt;str&gt;}
 - sign up at `/signup/` and `api:/signup/` {next line}
1. Users shall sign up with the following information
 - email (str)
 - username (str)
 - password (str)
1. User's passwords shall adhere to the following restrictions:
 - Must contain 8 characters
1. If a user requests a restricted page, they shall be redirected to the login page
1. Users shall be able to request a password reset link if they provide their email address or username
1. Users shall be able to change their email address or passwords through a settings page
 - settings at `/settings/`
 - password reset link at `api:/<username>/reset`
 - update user info at _POST_ `api:/<username>/update` {email: &lt;str&gt;}
 - update user password at _POST_ `api:/<username>/update_password/<temp_password_key>` {new_password: &lt;str&gt;}
1. Users shall be able to see all SSH keys associated with **any account**
 - at `/settings/ssh_keys/` and `api:/<username>/ssh_keys`
1. Users shall be able to add an SSH key to their account
 - at _POST_ `api:/<username>/ssh_keys/` {key_contents: &lt;str&gt;}
1. Users shall be able to remove any SSH key associated with only their account
 - at _DELETE_ `api:/<username>/ssh_keys/<sshkey_hexstring>/`
1. (extra credit) Users shall be able to associate their account with a gravatar profile
1. (extra credit) After logging in from a redirect, users will be redirected to the page they originally tried to access

## Class Entity Requirements
1. Classes shall have unique short_name's (or the text that would go into a URL)
1. Classes need not have unique long names
1. Classes shall be viewable at `/classes/<class_name>/`
1. "Classes" shall contain a list "Projects"
 - `api:/classes/<class_name>/projects`
1. Classes shall be owned by one teacher user
 - `api:/classes/<class_name>/owner`
1. "Classes" shall be administered by one or more teacher users
 - `api:/classes/<class_name>/teachers`
1. "Classes" shall reference and display student users who are "enrolled"
 - `api:/classes/<class_name>/students`
1. Teachers shall be able to add other teachers as administrators of a class in any amount of classes
 - _POST_ `api:/classes/<class_name>/teacher` {username: &lt;str&gt;}
1. Students shall be able to "enroll" in any amount of classes
 - _POST_ `api:/classes/<class_name>/student` {username: &lt;str&gt;}
1. Classes, when viewed, should show the following information:
 - The owner
 - Any teachers administering the class
 - Any students enrolled in the class
 - A list of projects in the class that are not yet due
 - (separately) A list of projects in the class that are over due

## Project Entity Requirements
1. Projects shall have unique short_name's in their class namespace (or the text that would go into a URL)
1. Projects need not have unique long names
1. Projects shall be viewable at `/classes/<class_name>/projects/<project_name>/`
1. Projects shall "map" to a single git repository
1. The mapped repository shall be clonable by adminstrators from the following URL:
 - ssh://gitsubmit.com:/&lt;classname&gt;/&lt;projectname&gt;.git
1. The associated git repository should be writable only by administrators
1. Projects shall be either team-based or individual assignments
 - This shall not be configurable after creation
1. Projects shall have a due-date
 - Configurable by _POST_ `api:/classes/<class_name>/projects/<project_name>/due_date` {date: &lt;date str&gt;}
1. Projects shall be owned by one teacher user
 - `api:/classes/<class_name>/projects/<project_name>/owner`
1. Projects, when viewed, should show the following information
 - If viewed by any user:
    - Project Name
    - Project Description
    - Parent class (with links)
    - Source Code browser
 - If viewed by a student enrolled in the parent class
    - A "Create Submission (fork)" button
 - If viewed by an administrator, all of the above plus:
    - Git URI's (e.g. ssh://gitsubmit.com/&lt;class_name&gt;/&lt;project_name&gt;.git)

## Submission Entity Requirements
1. Submissions should be assigned a name by the forking student
1. Submission names should be unique in their namespace
1. Submissions should be viewable at `<username>/submissions/<submission_name>`
1. Submissions shall "map" to a fork of a Project git repository
1. The mapped repository shall be clonable by owners from the following URL:
 - ssh://gitsubmit.com:/&lt;username&gt;/submissions/&lt;submission_name&gt;.git
1. The associated git repository should be writable only by contributors
1. The associated git repository should only be readable by contributors and administers of the parent project
1. If the parent project is team based and the max team member count has not been reached, any contributor shall be able to add other contributors
 - _POST_ `api:/<username>/submissions/<submission_name>/contributors/` {username: &lt;str&gt;}
1. Only the project owner shall be able to remove contributors, but not themselves
 - _DELETE_ `api:/<username>/submissions/<submission_name>/contributors/<username>`
1. Submissions should have a list of contributors, not exceeding the max member of the parent project
 - `api:/<username>/submissions/<submission_name>/contributors/`
1. Submissions, when viewed, should show the following information
 - If viewed by a non-contributor, non-administer:
    - Project Name
    - Unauthorized notice
 - Else, If viewed by any contributor or administer:
    - Project Name
    - Project Description
    - List of contributors
    - Parent project (with links)
    - Parent class (with links)
    - Source Code browser
    - Git URI's (e.g. ssh://gitsubmit.com/&lt;class_name&gt;/&lt;project_name&gt;.git)


## Professor User Requirements
1. Professors shall be able to create "classes"
 - at `/classes/create/` and _POST_ `api:/classes/` {class_name: &lt;str&gt;, url_name: &lt;str&gt;, description: &lt;str&gt;}
1. Professors shall be able to create "projects" inside classes they administer
 - at `/classes/<class_name>/projects/create/` and _POST_ `api:/classes/<class_name>/projects/` {project_name: &lt;str&gt;, url_name: &lt;str&gt;, description: &lt;str&gt;, team_based: &lt;bool&gt;, max_members: &lt;int&gt;, due_date: &lt;str&gt;}
1. Professors "dashboard" view should comprise of the following:
 - A list of classes they own or administer
 - A list of projects they own or manage

## Student User Requirements
1. Students shall be able to enroll in classes
 - _POST_ `api:/classes/<class_name>/student` {username: &lt;username&gt;}
1. Students shall be able to fork projects from classes they have enrolled in
 - _POST_ `api:/classes/<class_name>/projects/<project_name>/make_submission` {owner: &lt;str&gt;}
1. Students shall be able to add other contributors to valid projects they own or contribute to
 - _POST_ `api:/<username>/submissions/<submission_name>/contributors/` {username: &lt;str&gt;}
1. Student "dashboard" view should comprise of the following:
 - A list of classes they are enrolled in
 - A list of projects of classes they are enrolled in, arranged by due-date
 - A list of submissions they are contributors of, arranged by due-date

## Git-server Requirements
1. Git repositories shall only be accessible via the SSH protocol
1. Git repositories shall allow users to authenticate with any SSH key registered to their account
1. Submission repositories shall not accept pushes after their parent project's due date has expired
1. (extra credit) Submission repositories shall only accept pushes after the due date to the "latework" branch

## Git File API's
1. Any view that displays a git repository will follow these urls:
 - `api:/<prev_url>/source/<commit_hash_or_tag>/<filepath>`
1. The API should automatically determine if the filepath exists
1. If the filepath is a folder, the api will return a list of files or directories. The distinction between the two being if the filename ends in a / .
 - `{"files": ["file1.txt", "folder1/".]}`
1. If the filepath is a non-binary, the api will return the file's contents
 - `{"contents": "<file contents>", "binary": False}`
1. If the filepath is a binary file, the api will return the following
- `{"contents": "File is binary", "binary": True}`

## Source Code Browser (SCB) Requirements
1. SCB's shall only be viewable by users who are affiliated with the SCB's parent
 - For projects: students who are enrolled in parent class, or administering teachers
 - For submissions: teachers who administer parent class, or contributing students
1. SCB for any project should be viewable at
 - `/classes/<class_name>/projects/<project_name>/source/<commit_path>/<filepath>`
1. SCB for any submissions should be viewable at
 - `/<username>/submissions/<submission_name>/source/<commit_path>/<filepath>`
1. SCB's shall be able to show a git-log style list of commits of the currently selected branch
1. SCB's shall be able to switch between any branches
1. SCB's shall be able to compare files between two commits (this extends to "branches", which would just be the latest commit)
1. SCB's shall be able to compare work directories between two commits (extends to branches)
1. SCB's shall only display unified diffs
1. (extra credit) SCB's shall also display side-by-side diffs


## (extra credit) Submission team-based pull request Requirements
1. On team-based submission repositories, no pushes shall be accepted to the "master" branch; instead, all changes must come from code-reviewed pull requests