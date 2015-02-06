Here are some thoughts on routing. When we created Fluencia, I found routes to be
more complicated than I had expected, so I'm trying to get out ahead of it this
time. Feedback welcome!

# Learn from RoR

-   <http://guides.rubyonrails.org/routing.html>
-   <http://stackoverflow.com/questions/2614858/ruby-on-rails-differentiating-plural-vs-singular-resource-in-a-rest-api>
-   Resources are nouns. Routes are verbs.
-   A Model in Ember is really more like a schema: a blueprint, a definition.
    A Record is an instance of a model: a from the database, an individual
    item.
-   Consider singular vs. plural resources.
    -   Resources that have ids are plural (projects) vs resources that do not
        which are singular (profile).
    -   Plural: projects, complaints, tags, accounts (for admins), users (for admins).
    -   Singular: profile, account (for users), password. Generally cannot be
        created or destroyed: they always exist.
-   Collection actions are: index/list, new (form), create (POST)
-   Member actions are: show, edit, update, destroy
-   Profile = user-editable part of User. (they cannot edit their id, for example).
-   Of course, RoR is a traditional website, so there is only one set of
    routes. SPAs have two sets: server side routes and client side routes. In
    particular, one client-side route can involve talking to many server-side
    routes, going through a models and a data adapter.
-   SPAs can do in-place editing. Edit on the same page that you show a
    resource. Or create a new resource on the same page that you list all the
    existing ones.
-   SPAs also have child views: list+detail pattern: show a list of all
    resources, and when user selects one, **also** show it in detail while still
    showing the full list.

# Plural

## Canonical traditional website (RoR)

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">name</th>
<th scope="col" class="left">action</th>
</tr>
</thead>

<tbody>
<tr class="tr-odd">
<td class="left">GET /resources</td>
<td class="left">index</td>
<td class="left">list (view) many</td>
</tr>


<tr class="tr-even">
<td class="left">GET /resources/new</td>
<td class="left">new (form)</td>
<td class="left">get a form to create one</td>
</tr>


<tr class="tr-odd">
<td class="left">POST \\/resources</td>
<td class="left">create</td>
<td class="left">server: create one</td>
</tr>


<tr class="tr-even">
<td class="left">GET \\/resources/:resource<sub>id</sub></td>
<td class="left">show</td>
<td class="left">view one</td>
</tr>


<tr class="tr-odd">
<td class="left">GET \\/resources/:resource<sub>id</sub>/edit</td>
<td class="left">edit</td>
<td class="left">edit one</td>
</tr>


<tr class="tr-even">
<td class="left">PUT \\/resources/:resource<sub>id</sub></td>
<td class="left">update</td>
<td class="left">server: update one</td>
</tr>


<tr class="tr-odd">
<td class="left">DELETE  \\/resources/:resource<sub>id</sub></td>
<td class="left">destroy</td>
<td class="left">server: delete one</td>
</tr>
</tbody>
</table>

## SPA client

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">name</th>
<th scope="col" class="left">action</th>
</tr>
</thead>

<tbody>
<tr class="tr-odd">
<td class="left">\\/resources</td>
<td class="left">index</td>
<td class="left">list (view) many, create</td>
</tr>


<tr class="tr-even">
<td class="left">\\/resources/:resource<sub>id</sub></td>
<td class="left">show</td>
<td class="left">view one, edit one in place</td>
</tr>
</tbody>
</table>

# singular

## Canonical traditional website (RoR)

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">name</th>
<th scope="col" class="left">action</th>
</tr>
</thead>

<tbody>
<tr class="tr-odd">
<td class="left">GET /resource/new</td>
<td class="left">new (form)</td>
<td class="left">get a form to create one</td>
</tr>


<tr class="tr-even">
<td class="left">GET /resource</td>
<td class="left">show</td>
<td class="left">view one</td>
</tr>


<tr class="tr-odd">
<td class="left">GET /resource/edit</td>
<td class="left">edit</td>
<td class="left">edit one</td>
</tr>


<tr class="tr-even">
<td class="left">PUT /resource</td>
<td class="left">update</td>
<td class="left">server: update one</td>
</tr>
</tbody>
</table>

## SPA client

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">name</th>
<th scope="col" class="left">action</th>
</tr>
</thead>

<tbody>
<tr class="tr-bottom">
<td class="left">/resource</td>
<td class="left">show</td>
<td class="left">view one, edit one in place</td>
</tr>
</tbody>
</table>

# Consider auth

-   Auth state can change route behavior.
-   When user is unauthd, some routes lead back to a few routes.
-   Similar can happen when user is authd.
-   When you're auth'd, there's an implicit account id, user id.

# login

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">authd?</th>
<th scope="col" class="left">actions</th>
<th scope="col" class="left">invision</th>
</tr>
</thead>

<tbody>
<tr class="tr-odd">
<td class="left">/login</td>
<td class="left">no</td>
<td class="left">auth, then go to dashboard</td>
<td class="left"><a href="https://projects.invisionapp.com/d/main#/console/2236096/54149889/preview">link</a></td>
</tr>


<tr class="tr-even">
<td class="left">/login</td>
<td class="left">yes</td>
<td class="left">go to dashboard</td>
<td class="left">&#xa0;</td>
</tr>


<tr class="tr-odd">
<td class="left">/logout</td>
<td class="left">no</td>
<td class="left">go to /login</td>
<td class="left">&#xa0;</td>
</tr>


<tr class="tr-even">
<td class="left">/logout</td>
<td class="left">yes</td>
<td class="left">unauth, then go to /login</td>
<td class="left">&#xa0;</td>
</tr>
</tbody>
</table>

# account (user perspective)

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">authd?</th>
<th scope="col" class="left">notes</th>
<th scope="col" class="left">invision</th>
</tr>
</thead>

<tbody>
<tr class="tr-odd">
<td class="left">/account/new</td>
<td class="left">no</td>
<td class="left">creates an account, project, and user!</td>
<td class="left"><a href="https://projects.invisionapp.com/d/main#/console/2236096/54149885/preview">link</a></td>
</tr>


<tr class="tr-even">
<td class="left">\\/account/new</td>
<td class="left">yes</td>
<td class="left">go to dashbard</td>
<td class="left">&#xa0;</td>
</tr>


<tr class="tr-odd">
<td class="left">\\/account/:account<sub>id</sub>/user/new</td>
<td class="left">no</td>
<td class="left">creates a user who is associated with an account. how to make it invite-only?</td>
<td class="left">&#xa0;</td>
</tr>


<tr class="tr-even">
<td class="left">\\/account/:account<sub>id</sub>/user/new</td>
<td class="left">yes</td>
<td class="left">go to dashboard</td>
<td class="left">&#xa0;</td>
</tr>


<tr class="tr-odd">
<td class="left">/account</td>
<td class="left">(reqd)</td>
<td class="left">in-place editing</td>
<td class="left"><a href="https://projects.invisionapp.com/d/main#/console/2236096/54564630/preview">link</a></td>
</tr>
</tbody>
</table>

# accounts (admin perspective)

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">invision</th>
</tr>
</thead>

<tbody>
<tr class="tr-odd">
<td class="left">\\/accounts</td>
<td class="left">&#xa0;</td>
</tr>


<tr class="tr-even">
<td class="left">\\/accounts/:account<sub>id</sub></td>
<td class="left">&#xa0;</td>
</tr>
</tbody>
</table>

# password

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">authd?</th>
<th scope="col" class="left">actions</th>
<th scope="col" class="left">invision</th>
</tr>
</thead>

<tbody>
<tr class="tr-odd">
<td class="left">/password/edit</td>
<td class="left">(reqd)</td>
<td class="left">in-place update password</td>
<td class="left"><a href="https://projects.invisionapp.com/d/main#/console/2236096/54200322/preview">link</a></td>
</tr>


<tr class="tr-even">
<td class="left">/password/reset</td>
<td class="left">no</td>
<td class="left">start reset flow</td>
<td class="left"><a href="https://projects.invisionapp.com/d/main#/console/2236096/55687727/preview">link</a></td>
</tr>


<tr class="tr-odd">
<td class="left">\\/password/reset</td>
<td class="left">yes</td>
<td class="left">go to \\/password/edit</td>
<td class="left">&#xa0;</td>
</tr>


<tr class="tr-even">
<td class="left">\\/password/reset/token/:token<sub>id</sub></td>
<td class="left">no</td>
<td class="left">finish reset flow</td>
<td class="left"><a href="https://projects.invisionapp.com/d/main#/console/2236096/55687725/preview">link</a></td>
</tr>


<tr class="tr-odd">
<td class="left">\\/password/reset/token/:token<sub>id</sub></td>
<td class="left">yes</td>
<td class="left">go to /password/edit</td>
<td class="left">&#xa0;</td>
</tr>
</tbody>
</table>

# profile

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">notes</th>
<th scope="col" class="left">invision</th>
</tr>
</thead>

<tbody>
<tr class="tr-bottom">
<td class="left">/profile</td>
<td class="left">in-place editing</td>
<td class="left"><a href="https://projects.invisionapp.com/d/main#/console/2236096/55255856/preview">link</a></td>
</tr>
</tbody>
</table>

# projects

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">notes</th>
<th scope="col" class="left">invision</th>
</tr>
</thead>

<tbody>
<tr class="tr-odd">
<td class="left">\\/projects</td>
<td class="left">view, create</td>
<td class="left">&#xa0;</td>
</tr>


<tr class="tr-even">
<td class="left">\\/projects/:project<sub>id</sub></td>
<td class="left">edit</td>
<td class="left">&#xa0;</td>
</tr>
</tbody>
</table>

# dashboard

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">invision</th>
</tr>
</thead>

<tbody>
<tr class="tr-bottom">
<td class="left">/dashboard</td>
<td class="left"><a href="https://projects.invisionapp.com/d/main#/console/2236096/55064222/preview">link</a></td>
</tr>
</tbody>
</table>

# complaints

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />
</colgroup>
<thead>
<tr class="tr-top">
<th scope="col" class="left">route</th>
<th scope="col" class="left">invision</th>
</tr>
</thead>

<tbody>
<tr class="tr-odd">
<td class="left">\\/complaints</td>
<td class="left"><a href="https://projects.invisionapp.com/d/main#/console/2236096/54558566/preview">link</a></td>
</tr>


<tr class="tr-even">
<td class="left">\\/complaint/:complaint<sub>id</sub></td>
<td class="left">&#xa0;</td>
</tr>
</tbody>
</table>
