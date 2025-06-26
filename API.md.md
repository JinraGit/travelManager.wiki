# 📘 API-Spezifikation – BusinessTrip Backend

## 🔗 Übersicht aller Endpunkte

| Bereich    | Methode | Pfad                             | Beschreibung                                      | Details |
|-----------|---------|----------------------------------|--------------------------------------------------|---------|
| Account   | POST    | `/accounts/signup`              | Benutzerregistrierung                            | [📄](./accounts_post_signup.md) |
| Account   | POST    | `/accounts/signin`              | Benutzer-Login & Token                           | [📄](./accounts_post_signin.md) |
| Account   | GET     | `/accounts`                     | Alle Benutzer auflisten                          | [📄](./accounts_get_all.md) |
| Account   | GET     | `/accounts/{id}`                | Einzelnes Benutzerkonto abrufen                  | [📄](./accounts_get_id.md) |
| Account   | POST    | `/accounts/admin/create`        | Account mit Rolle erstellen (Admin)              | [📄](./accounts_post_admin_create.md) |
| Account   | PUT     | `/accounts/{id}/role`           | Benutzerrolle ändern                             | [📄](./accounts_put_id_role.md) |
| Account   | DELETE  | `/accounts/{id}`                | Benutzer löschen                                 | [📄](./accounts_delete_id.md) |
| Trip      | POST    | `/trips`                        | Neuen Trip erstellen                             | [📄](./trips_post.md) |
| Trip      | GET     | `/trips`                        | Alle Trips des Accounts                          | [📄](./trips_get_all.md) |
| Trip      | GET     | `/trips/{id}`                   | Einzelner Trip anhand ID                         | [📄](./trips_get_id.md) |
| Trip      | PATCH   | `/trips/{id}`                   | Trip bearbeiten                                  | [📄](./trips_patch_id.md) |
| Trip      | DELETE  | `/trips/{id}`                   | Trip löschen                                     | [📄](./trips_delete_id.md) |
| Meeting   | GET     | `/meetings/list/{tripId}`       | Meetings eines Trips laden (via accountId)       | [📄](./meetings_get_list_tripid.md) |
| Meeting   | GET     | `/meetings/{meetingId}`         | Einzelnes Meeting abrufen                        | [📄](./meetings_get_meetingid.md) |
| Meeting   | POST    | `/meetings/create`              | Neues Meeting erstellen                          | [📄](./meetings_post_create.md) |
| Meeting   | PUT     | `/meetings/edit/{meetingId}`    | Meeting aktualisieren                            | [📄](./meetings_put_edit_meetingid.md) |
| Meeting   | DELETE  | `/meetings/delete/{meetingId}`  | Meeting löschen                                  | [📄](./meetings_delete_meetingid.md) |
