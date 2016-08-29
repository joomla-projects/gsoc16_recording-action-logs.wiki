# Add Rows to the Database Tables
Every extension that has events needed to be logged, needs to add its name to `#__user_logs_extensions` table as follows:
- **extension** : The name of your extension (The one in the manifest file <name> tag)

If you use events that are triggered by the system ([Joomla core events](https://docs.joomla.org/Plugin/Events)), you will need to add the following data to `#__user_logs_tables_data` table as follows:
- **type_title** : The title that will be shown on the logs message. For example(New **article** created, its title is "Hello World") where `article` is the title for `com_content` component entries.
- **type_alias** : <component name>.<type name>. For example: "com_content.article" or "com_content.category".
- **title_holder** : The member of the table that holds the value of the title. For example: In **onContentAfterSave** event, there are three parameters, one of them is $content which is a JTable for the saved content. This JTable object in `com_content` has the title value in a member variable called `title` and in `com_banners` in a member called `name`.
- **table_values** : This is a JSON like string contains two parameters "table_type" and "table_prefix". They are needed in some events which has **Primary Keys** of changed rows passed to the event. For example: **onContentChangeState** event has `$pks` parameter which is an array of the ids of the affected rows. To get the title of the content that changed its state, we need to know the JTable that can be used to retrieve such data from the database.
It's written like this `{"table_type":"Content","table_prefix":"JTable"}`

# Extending the Plugin
## Storing the logs
If your extension uses the [Joomla core events](https://docs.joomla.org/Plugin/Events), you won't need to extend the plugin with more that adding your extension to the tables as mentioned above. But, if you have custom events that you need to add to the logs, you will need to make a plugin that when your events are trigger, it will add that action to the database.

If you go and see the userlogs plugin from this link https://github.com/joomla-projects/gsoc16_recording-action-logs/blob/staging/plugins/system/userlogs/userlogs.php#L78 , you will find that all logs go through a function called `addLogsToDb` which has two parameters: $message, $context. 
- **$message** : It's an array that contains the elements that you will need to add to the message of your event.
    - - For example:
`$message = array(
	'title' => $title_holder,
	'isNew' => $isNew_string,
	'event' => 'onContentAfterSave',
	'type'  => $type_title,
);`
- **$context** : It's a string of the name of the component that triggered the event. (`com_content`,`com_contacts` , etc.)
## Viewing the logs
The logs messages will be stored as JSON like string (For example `{"title":"Hello World","isNew":"true","event":"onContentAfterSave","type":"article"}`).

To change this format into readable format, you will need to use the event `onLogMessagePrepare` which is triggered before showing the message. This event is triggered with two parameters:
- **&$message** : The message that you need to change (passed by reference)
- $extension : The extension that triggered the event.

To see this event in action, you can take a look on it here https://github.com/joomla-projects/gsoc16_recording-action-logs/blob/staging/plugins/system/userlogs/userlogs.php#L572