# 4 Types of Roles
* League Administrator: create teams, invite/create players, manage league settings (periods, duration, max fouls, number of games, playoff format), create games
* Team Administrator: invite/create players, create games, can manage several teams, each team can have several administrators, update icon
* Player: link to facebook/google, update icon
* Fan: link to facebook/google, update icon, post photos (to instagram or whatsapp?)

_All require login_

* need an email service (sendgrid, 12k per month free)

schema
users: roles
roles: id, role, description (league, team, player)
user_roles: user_id, role_id

all users have icon, email, username, can link to facebook/google/twitter

