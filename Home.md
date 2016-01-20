API Endpoints
===

- [POST /api/signup](#post-apisignup) :white_check_mark:
- [POST /api/login](#post-apilogin) :white_check_mark:
- [POST /api/reset-password](#post-apireset-password) :white_check_mark:
- [POST /api/confirm-reset-password](#post-apiconfirm-reset-password) :white_check_mark:
- [PUT /api/profile](#put-apiprofile) :white_check_mark:
<br /><br />
- [GET /api/projects](#get-apiprojects) :white_check_mark:
- [GET /api/project](#get-apiproject) :white_check_mark:
- [POST /api/project](#post-apiproject) :white_check_mark:
- [PUT /api/project](#put-apiproject) :white_check_mark:
- [DELETE /api/project](#delete-apiproject) :white_check_mark:
<br /><br />
- [GET /api/pages](#get-apipages) :white_check_mark:
- [GET /api/page](#get-apipage) :white_check_mark:
- [POST /api/page](#post-apipage) :white_check_mark:
- [PUT /api/page](#put-apipage) :white_check_mark:
- [DELETE /api/page](#delete-apipage) :white_check_mark:
<br /><br />
- [GET /api/translations](#get-apitranslations) :white_check_mark:
- [POST /api/translations](#post-apitranslations) :white_check_mark:
- [PUT /api/translations](#put-apitranslations) :white_check_mark:
- [DELETE /api/translations](#delete-apitranslations) :white_check_mark:
<br /><br />
- [GET /api/team-members](#get-apiteam-members) :white_check_mark:
- [GET /api/team-member](#get-apiteam-member) :white_check_mark:
- [POST /api/team-member](#post-apiteam-member) :white_check_mark:
- [PUT /api/team-member](#put-apiteam-member)
- [DELETE /api/team-member](#delete-apiteam-member)
- [POST /api/invite-team-member](#post-apiinvite-team-member) :white_check_mark:
- [POST /api/check-invite-token](#post-apicheck-invite-token) :white_check_mark:
<br /><br />
- [POST /api/upload](#post-apiupload)


Error messages
===

Backend returns just one or two word error messages and they work like error codes, for example:
if email exists backend returns ```{ error: "email-exists" }``` and if slug exists backend returns ```{ error: "slug-exists" }```, therefore client should use backend error messages just to figure out what happened and not for printing to the user.

**Messages and their meanings:**
<table>
<tr>
<td>server-error</td>
<td>An error that is not directly related to API call. A database connection problem, server exception and etc.</td>
</tr>
<tr>
<td>invalid-parameters</td>
<td>Parameters requried by an API call are missing.</td>
</tr>
<tr>
<td>invalid-token</td>
<td>A user session token sent by client is invalid or expired.</td>
</tr>
<tr>
<td>invalid-password-token</td>
<td>A password reset token sent by client is invalid or expired.</td>
</tr>
<tr>
<td>invalid-invite-token</td>
<td>A project team invite token sent by client is invalid or expired.</td>
</tr>
<tr>
<td>invalid-credentials</td>
<td>Email/password combination sent by client doesn't match any records in database.</td>
</tr>
<tr>
<td>invalid-email</td>
<td>Email is not formatted correctly.</td>
</tr>
<tr>
<td>invalid-permission</td>
<td>Permission name sent by client is invalid.</td>
</tr>
<tr>
<td>password-nomatch</td>
<td>Two passwords sent by client doesn't match.</td>
</tr>
<tr>
<td>wrong-password</td>
<td>Password sent by client doesn't match the password in database.</td>
</tr>
<tr>
<td>email-exists</td>
<td>User with this email already exists in database.</td>
</tr>
<tr>
<td>slug-exists</td>
<td>Project with this slug already exists in database.</td>
</tr>
<tr>
<td>permission-denied</td>
<td>Current user doesn't have necessary permission to do the requested action.</td>
</tr>
<tr>
<td>empty-fields</td>
<td>Required parameters are empty or missing.</td>
</tr>
</table>




POST /api/signup
===========================
Client sends two passwords, email and project's "slug".

```js
{
    email: "lorem@ipsum.com",
    password: "lorem",
    passwordRepeated: "lorem",
    slug: "something"
}
```

Client does check email validity and password match, but backend also checks them for security.
Backend also checks if email exists and if project's slug exists and responds with an error message if that's the case.

If every test passes, backend creates a new user, creates an empty project for the user, 
creates a session token and responds with data that looks like this:
```js
{
    id: "1",
    email: "lorem@ipsum.com",
    firstName: "",
    lastName: "",
    mobilePhone: "",
    sessionToken: "x3424cvz3c56xzv4c2vcxzv1"
}
```

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-email" }
{ error: "password-nomatch" }
{ error: "email-exists" }
{ error: "slug-exists" }
```




POST /api/login
===========================
This API call has dual mode. One with email and password and one with just sessionToken.

```js
{
    email: "lorem@ipsum.com",
    password: "lorem"
}
{
    sessionToken: "x3424cvz3c56xzv4c2vcxzv1"
}
```

If client sends email and password, backend does usual authentication procedure and responds 
either with an error "invalid-credentials" or with successful data.
If client sends just sessionToken, backend checks if that token is "valid", whatever meaning that word has
in the backend's context and responds either with error "invalid-token" or with successful data.

Successful login response is same as response after successful signup:
```js
{
    id: "1",
    email: "lorem@ipsum.com",
    firstName: "",
    lastName: "",
    mobilePhone: "",
    sessionToken: "x3424cvz3c56xzv4c2vcxzv1"
}
```
Possible errors:
```js
{ error: "server-error" } 
{ error: "invalid-credentials" } 
{ error: "invalid-token" }
```





POST /api/reset-password
===========================
Client sends an email address. 

```js
{
    email: "lorem@ipsum.com"
}
```

If email address exists in database, backend generates password reset token 
with 1 hour timespan or so and sends email (using mailgun.com or smth.) to the user with a template that looks like this:
```
http://platform.elva.org/confirm-reset-password?token=34b5234v52345d24g243v5234342bvcdg4d223
```

This is an example html for that email:
```html
<h2>Password Reset Instructions</h2>
Click <a href="http://platform.elva.org/confirm-reset-password?token=34b5234v52345d24g243v5234342bvcdg4d223">
<b>here</b></a> to reset password or use a direct link below: <br /><br />
http://platform.elva.org/confirm-reset-password?token=34b5234v52345d24g243v5234342bvcdg4d223
```

For security reasons there's no error for this API call, if email doesn't exists backend just ignores the call.




POST /api/confirm-reset-password
===========================
Client sends the received password token (from url) with new two passwords that user entered into a form.

```js
{
    password: "newlorem",
    passwordRepeated: "newlorem",
    passwordResetToken: "34b5234v52345d24g243v5234342bvcdg4d223"
}
```

Backend checks if password reset token is still valid and changes the user's password.

Possible errors:
```js
{ error: "server-error" } 
{ error: "password-nomatch" } 
{ error: "invalid-password-token" }
```







&nbsp;

&nbsp;

* * *

### Session
For all other API calls below client is required to send a session token parameter as HTTP header for every request.
```js
jQuery.ajax({
    url: '/api/something',
    headers: { 'x-session-token': 'v5234342bvcdg4d22' }
});
``` 
Even if client doesn't have a session token, the header should be present with an empty value.
Backend can return more sensitive/detailed data for the same API call if it receives a valid session token.

* * *

&nbsp;

&nbsp;




PUT /api/profile
===========================
Client sends only the fields it wants to update.

```js
{
    lastName: "Smith",
    oldPassword: "something",
    newPassword: "something-else",
    newPasswordRepeated: "something-else"
}
```

Backend checks if session is valid and updates the user's data.
If password fields or email is present backend does the same checks as it does on `/api/signup` request.

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "wrong-password" }
{ error: "password-nomatch" }
{ error: "email-exists" }
```








GET /api/projects
===========================
Client doesn't send any parameters.
Backend checks if session is valid and responds with a list of user's projects:

```js
[
    {
        id: "1",
        title: "lorem",
        description: "ipsum",
        slug: "test",
        permission: "Owner",            // syntactic sugar. not part of the project model.
        languages: ["nl", "en", "es"],  // syntactic sugar. not part of the project model.
        settings: {
            defaultPageId: "47",
            defaultLanguage: "en",
            ...
        }
    },
    {
        id: "2",
        title: "lorem",
        description: "ipsum",
        slug: "test",
        permission: "Editor",
        languages: ["fr", "en"],
        settings: {
            defaultPageId: "32",
            defaultLanguage: "en",
            ...
        }
    }
]
```

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
```


GET /api/project
===========================
Client sends projectId.

```js
{
    projectId: "1"
}
```

Backend responds with generic project data (for guest usage) 
and only if userId is present and user has valid permissions, 
backend appends any admin specific sensitive data to the response.

```js
{
    id: "1",
    title: "lorem",
    description: "ipsum",
    slug: "test",
    permission: "Owner",
    languages: ["fr", "en"],
    settings: {
        defaultPageId: "47",
        defaultLanguage: "en",
        ...
    }
}
```


POST /api/project
===========================
Client sends data required for backend to create a new project.

```js
{
    userId: "1",
    title: "Lorem",
    description: "ipsum",
    slug: "something",
    languages: ["en", "es"],
    settings: {
        defaultLanguage: "en"
    }
}
```

Backend checks if session is valid and creates a new project.

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "slug-exists" }
```


PUT /api/project
===========================
Client sends projectId and only the fields it wants to update.

```js
{
    projectId: "47",
    description: "ipsum",
    languages: ["en", "es", "fr"],
    settings: {
        defaultLanguage: "fr"
    }
}
```

Backend checks if user has necessary permission to do the update action and updates the project.

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "slug-exists" }
{ error: "permission-denied" }
```


DELETE /api/project
===========================
Client sends projectId.

```js
{
    projectId: "47"
}
```

Backend checks if user has permission to delete the project and marks it as deleted.

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "permission-denied" }
```









GET /api/pages
===========================
Client sends projectId.

```js
{
    projectId: "1"
}
```

Backend responds with generic list of project's pages (for guest usage) 
and only if session token is present and user has valid permissions, 
backend appends any admin specific sensitive data to the response.

```js
[
    {
        id: "1",
        projectId: "47",
        type: "page",
        title: "Lorem",
        slug: "default-page",
        markup: "<div class="element-1"></div><div class="element-2"></div>",
        settings: {
            hidden: true,
            option: "value",
            ...
        }
    },
    {
        id: "2",
        projectId: "47",
        type: "page",
        title: "Lorem",
        slug: "default-page",
        markup: "<div class='element-1'></div><div class='element-2'></div>",
        settings: {
            hidden: true,
            option: "value",
            ...
        }
    }
]
```


GET /api/page
===========================
Client sends pageId.

```js
{
    pageId: "1"
}
```

Backend responds with generic page data (for guest usage) 
and only if session token is present and user has valid permissions, 
backend appends any admin specific sensitive data to the response.

```js
{
    id: "2",
    projectId: "47",
    type: "page",
    title: "Lorem",
    slug: "default-page",
    markup: "<div class='element-1'></div><div class='element-2'></div>",
    settings: {
        hidden: true,
        option: "value",
        ...
    }
}
```


POST /api/page
===========================
Client sends projectId and data required for backend to create a page.

```js
{
    projectId: "1",
    type: "layout",
    sortOrder: "1",
    title: "Lorem",
    slug: "something",
    markup: "<div></div>",
    settings: {}
}
```

Backend checks if user has permission to create a page in that project and creates a new page.
Backend does not need to check uniqueness of the slug or page type.

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "permission-denied" }
```


PUT /api/page
===========================
Client sends pageId, projectId and only the fields it wants to update.

```js
{
    projectId: "1",
    pageId: "1",
    parentId: "2",
    type: "revision",
    sortOrder: "7",
    markup: "<div class='element-1'></div>"
}
```

Backend checks if user has necessary permission to do the update action and updates the page.

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "permission-denied" }
```


DELETE /api/page
===========================

Client sends pageId and projectId.

```js
{
    projectId: "47",
    pageId: "1"
}
```

Backend checks if user has permission to delete the page and changes its status as "deleted".

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "permission-denied" }
```





GET /api/translations
===========================
Client sends projectId and optional translation key.

```js
{
    projectId: "1"
}
```

Backend responds with list of all project translations.

```js
[
    {
        "projectId": 47,
        "lang": "en"
        "key": "key1",
        "value": "something"
    },
    {
        "projectId": 47,
        "lang": "it"
        "key": "key1",
        "value": "qualcosa"
    },
    {
        "projectId": 47,
        "lang": "en"
        "key": "key2",
        "value": "something else"
    },
    {
        "projectId": 47,
        "lang": "it"
        "key": "key2",
        "value": "qualcos'altro"
    }
]
```

If translation key is present, backend responds with an array of all translations for that key.

```js
{
    projectId: "1",
    key: "key1"
}
```

```js
[
    {
        "projectId": 47,
        "lang": "en"
        "key": "key1",
        "value": "something"
    },
    {
        "projectId": 47,
        "lang": "it"
        "key": "key1",
        "value": "qualcosa"
    },
]
```


POST /api/translations
===========================
Client sends projectId and a list of translations to add.

```js
{
    projectId: 47,
    translations: [
        {
            "projectId": 47,
            "lang": "es"
            "key": "key1",
            "value": "algo"
        }
    ]
}
```

Backend checks if user has permission to create a translation in that project and creates a new translation entry for every item in the array.

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "permission-denied" }
```


PUT /api/translations
===========================
Client sends projectId and a list of translations to update.

```js
{
    projectId: 47,
    translations: [
        {
            "projectId": 47,
            "lang": "es"
            "key": "key1",
            "value": "algo"
        }
    ]
}
```

Backend checks if user has permission to update a translation in that project and updates all translation entries in the array.

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "permission-denied" }
```


DELETE /api/translations
===========================

Client sends projectId a list of translations to delete.

```js
{
    projectId: 47,
    translations: [
        {
            "projectId": 47,
            "key": "key1"
        },
        {
            "projectId": 47,
            "key": "key2"
        }
    ]
}
```

Backend checks if user has permission to delete the translation and marks it as deleted.

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-token" }
{ error: "permission-denied" }
```





GET /api/team-members
===========================
Client sends project id.

```js
{
    projectId: 1
}
```

Backend checks if authenticated user has permission to do the request and returns list of project's team members.

```js
[
    {
        id: 1,
        email: "john@example.org",
        first_name: "John",
        last_name: "Doe",
        permission: "Owner"
    },
    {
        id: 2,
        email: "nicola@example.org",
        first_name: "Nicola",
        last_name: "Johnson",
        permission: "Administrator"
    },
    {
        id: 3,
        email: "eric@example.com",
        first_name: "Eric",
        last_name: "Smith",
        permission: "Editor"
    }
]
```

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-parameters" }
{ error: "invalid-token" }
{ error: "permission-denied" }
```


GET /api/team-member
===========================
Client sends project id and member id.

```js
{
    projectId: 1,
    memberId: 1
}
```

Backend checks if authenticated user has permission to do the request and returns a team member info.

```js
{
    id: 1,
    email: "john@example.org",
    first_name: "John",
    last_name: "Doe",
    permission: "Owner"
}
```

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-parameters" }
{ error: "invalid-token" }
{ error: "permission-denied" }
```


POST /api/team-member
===========================

Client sends invite token it received from `/team/signup?token=435235454325235243` page and other parameter required to create a new user.

```js
{
    inviteToken: "435235454325235243",
    password: "12345678",
    passwordRepeated: "12345678",
    firstName: "John",
    lastName: "Doe"
}
```

Backend creates a new user, adds them to the project, authenticates them and responds with the same user data returned after `/login` API call.

```js
{
    id: "1",
    email: "lorem@ipsum.com",
    firstName: "John",
    lastName: "Doe",
    mobilePhone: "",
    sessionToken: "x3424cvz3c56xzv4c2vcxzv1"
}
```

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-invite-token" }
{ error: "password-nomatch" }
{ error: "email-exists" }
{ error: "empty-fields" }
```


PUT /api/team-member
===========================



POST /api/invite-team-member
===========================

Client sends project id, email and permission name.

```js
{
    projectId: 1,
    email: "example@example.com",
    permission: "editor"
}
```

Backend checks if current user has permission to add new team members and sends invite message to specified email address with a link: `/team/signup?token=3415daf4546141345413dfdsa&title=ProjectTitle`


Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-parameters" }
{ error: "invalid-token" }
{ error: "invalid-email" }
{ error: "invalid-permission" }
{ error: "permission-denied" }
```


POST /api/check-invite-token
===========================

Client sends invite token it received from `/team/signup?token=435235454325235243` page.

```js
{
    inviteToken: "435235454325235243"
}
```

If user is already signed up, but isn't part of the project, backend adds them to the project and responds with `true`. Client can redirect user to homepage `/` and if user is already logged in, they will see the new project or if they're logged out, they will see a login form.

```js
{ signedUp: true }
```

If user isn't already signed up, Backend responds `false` and client can show a sign-up form.
```js
{ signedUp: false }
```

Possible errors:
```js
{ error: "server-error" }
{ error: "invalid-invite-token" }
```






POST /api/upload
===========================
