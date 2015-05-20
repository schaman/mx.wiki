# MailEx is a bulk mailing system

## Campaign bundle

Campaign bundle controls how mails are sent. It knows nothing about subscribers, confirmations, groups and so on. You create a campaign, fill it with mails (create a mail for each recipient in campaign), and tell it to send itself. It makes sure your mails are sent, and receives callbacks to mark mails with statuses – sent, delivered, open, click and unsub.

* **Campaign** is a set of messages sent to multiple recipients. They all have same subject and text.
* **Mail** is a single message to one recepient of a campaign.

Campaigns are composed with flow bundle, however campaign-related features are documented in this section.

### Composing

Email message usually contains two parts – plain text part and html part with formatting and images. Although both parts presence is not required by standard, most email providers treat messages containing html part only as spam.

Therefore, campaign messages are using [Markdown](#markdown-cheatsheet), which is easily rendered to both html and plain text.

Campaign page contains three tabs:
* **source** – markdown code
* **preview** – rendered with markdown+templating to message html part
* **plain text** – rendered with templating only to message plain text part

### Markdown cheatsheet

* Single line breaks do not matter. To start a new paragraph, add a blank line. To insert line break inside paragraph, end a line with two or more spaces, then type return.

[Full markdown syntax](http://daringfireball.net/projects/markdown/)

### Previewing

Message is previewed in the result-closest manner possible. Thus, the mail to message author himself is created inside a campaign, and this mail is rendered to show a preview. Consider this when seeing stats – it has one extra message for message author.

### Templating

Message body can contain variables brought by [Twig templating engine](http://twig.sensiolabs.org/).

Use this delimiter to insert a variable: `{{ ... }}`, like this: `{{ mail.id }}`

Avaliable variables:

#### `{{m}}`

Used to track clicks on iCoach. Usage:
```
http://icoach.io/author/nickvorobiov/webinar/prolyubov?m={{m}}
```
will track link click.

> TODO:  
> filter | m  
> add ?m parameter and shorten url  
> preview-safe

#### `{{to_name}}`

Recipient name. Usage:
```
Dear {{to_name}},
```

#### `{{to_email}}`

Recipient email

#### `{{unsubscribe_url}}`

Unsubscribe URL

Usage:
```
[Click here to unsubscribe {{to_email}} from this mailing list]({{unsubscribe_url}}),
```

### Tracking

Open tracking is done automatically by footer tag.  A reference to `http://mx.icoach.io/open?m={{m}}` is already added to each message footer.

Click tracking is done automatically by replacing urls. Use `?m={{m}}`

If customer clicks/opens once again, a new click/open date is assigned

> Is that okay?

## Flow bundle

Flow is a set of campaigns sent to a set of subscribers.

### Members

Flow defines a set of subscribers as it's **members**.

Being subscriber just means system has your email and you have confirmed that it's yours. Subscribing implies email confirmation.

Being flow member means you are receiving campaigns from that flow. It does not need any confirmation.

> TODO:
> * Flow can be **public** or **private**. If the flow is public, subscribers can opt-in, opt-out and see message archive.
> * Flow can be active or achived

### Bulks / Newsletter

Bulk is a **date based** campaigns belonging to a flow.

Bulks are useful for date-based (newsletter) sending, like daily newspaper or monthly magazine. Every subscriber gets the same message at the same time. In January everyone gets January newsletter.

### Shots / Chain

Shot is a **subscription time based** campaigns belonging to a flow. It has no sending date, but defines a sending delay from the moment of subscription.

Shots are useful for subscription-date-based (chained) sending. Subscriber gets a chain of messages after subscription. If I subscribe 01 Nov, I get first message on 01 Nov, second on 02 Nov and so on. If I subscribe on 15 Dec, I get first message on 15 Dec, second on 16 Dec and so on. Each shot defines how long it should wait before sending.