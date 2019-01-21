Pompa is using [Liquid templates](https://shopify.github.io/liquid/) in order to provide a flexible way to create customized phishing campaigns. Liquid templates can be inputted in many fields in the phishing template. Each field, which accepts Liquid syntax is marked in the following way:

[liquid-template-mark](images/liquid-template-mark)


```
{
  "victim": {
    "id": 45098,
    "first_name": "Seth",
    "last_name": "Robinson",
    "display_name": "Seth Robinson",
    "gender": null,
    "department": null,
    "email": "root@nalewajski.pl",
    "comment": null,
    "code": "VjsXlhsUig",
    "state": "error",
    "sent_date": null,
    "message_id": "f96694fe-c301-40fa-8e11-a55eb5e1b6d5@nalewajski.pl",
    "last_error": "SocketError: getaddrinfo: Name or service not known",
    "error_count": 1,
    "scenario_id": 46,
    "target_id": 25903
  },
  "scenario": {
    "id": 46,
    "model": null,
    "campaign_id": 23,
    "template_id": 1,
    "mailer_id": 10,
    "group_id": 1
  },
  "campaign": {
    "id": 23,
    "name": "asdadas",
    "description": "test",
    "model": null,
    "start_date": null,
    "started_date": "2018-08-27T00:00:00.000Z",
    "finish_date": null,
    "finished_date": null,
    "state": "paused"
  },
  "group": {
    "id": 1,
    "name": "Test",
    "description": null
  },
  "template": {
    "id": 1,
    "name": "Test",
    "description": "xx",
    "sender_email": "root@nalewajski.pl",
    "sender_name": null,
    "base_url": "http://localhost:3000/api/public",
    "landing_url": "http://localhost:3000/api/public/?r=2MlLrepW&v=VjsXlhsUig",
    "subject": "Hello Seth Robinson!",
    "plaintext": "Test",
    "html": "<a href=\"http://localhost:3000/api/public/?r=2MlLrepW&v=VjsXlhsUig\">Click me!</a>"
  }
}
```