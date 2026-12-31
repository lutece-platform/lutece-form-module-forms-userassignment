# lutece-form-module-forms-userassignment

## Usage

When a form response is removed, alone or with its form, its user assignments are removed too. This is done just after the removal. If the server stops in between, the assignment stays, and an active assignment prevents the removal of the user: the following request cleans it.

```sql
DELETE FROM userassignment_resource_user WHERE resource_type = 'FORMS_FORM_RESPONSE' AND NOT EXISTS ( SELECT 1 FROM forms_response r WHERE r.id_response = userassignment_resource_user.id_resource );
```
