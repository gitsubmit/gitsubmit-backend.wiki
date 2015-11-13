# API
### POST

`api:/login/` {username: &lt;str&gt;, password: &lt;str&gt;}

`api:/signup/` {username: &lt;str&gt;, password: &lt;str&gt;, email: &lt;str&gt;}

***

`api:/<username>/reset` **{?}**

`api:/<username>/update` {email: &lt;str&gt;}

`api:/<username>/update_password/<temp_password_key>` {new_password: &lt;str&gt;}

`api:/<username>/ssh_keys/` <- `{key_name: <str>, key_contents: <str>}`

***

`api:/classes/` {class_name: &lt;str&gt;, url_name: &lt;str&gt;, description: &lt;str&gt;}

`api:/classes/<class_name>/student` {username: &lt;str&gt;}

`api:/classes/<class_name>/teacher` {username: &lt;str&gt;}

***

`api:/classes/<class_name>/projects/` {project_name: &lt;str&gt;, url_name: &lt;str&gt;, description: &lt;str&gt;, team_based: &lt;bool&gt;, max_members: &lt;int&gt;, due_date: &lt;str&gt;}

`api:/classes/<class_name>/projects/<project_name>/due_date` {date: &lt;date str&gt;}

`api:/classes/<class_name>/projects/<project_name>/make_submission` {owner: &lt;str&gt;}

***

`api:/<username>/submissions/<submission_name>/contributors/` {username: &lt;str&gt;}

### GET
`api:/<username>/ssh_keys` -> `[{key_name: <str>, key_contents: <str>}, ...]`

***

`api:/classes/`

`api:/classes/<class_name>/projects`

`api:/classes/<class_name>/owner`

`api:/classes/<class_name>/teachers`

`api:/classes/<class_name>/students`

***

`api:/classes/<class_name>/projects/<project_name>/owner`

***

`api:/<username>/submissions/<submission_name>/contributors/`

### DELETE
`api:/<username>/ssh_keys/<sshkey_name>/`

`api:/<username>/submissions/<submission_name>/contributors/<username>`

# Front
`/settings/`

`/settings/ssh_keys/`

`/classes/<class_name>/`

`/classes/create/`

`/classes/<class_name>/projects/<project_name>/`

`/classes/<class_name>/projects/create/`

`/classes/<class_name>/projects/<project_name>/source/<commit_path>/<filepath>`

`/<username>/submissions/<submission_name>/`

`/<username>/submissions/<submission_name>/source/<commit_path>/<filepath>`