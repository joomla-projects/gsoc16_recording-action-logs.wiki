# Add Rows to the Database Tables
Every extension that has events needed to be logged, needs to add its name to `#__user_logs_extensions` table as follows:
- **extension** : The name of your extension (The one in the manifest file <name> tag)

If you use events that are triggered by the system, you will need to add the following data to `#__user_logs_tables_data` table as follows:
- **type_title** : The title that will be shown on the logs message. For example(New **article** created, its title is "Hello World") where `article` is the title for `com_content` component entries.
- **type_alias** : <component name>.<type name>. For example: "com_content.article" or "com_content.category".
- **title_holder** : The member of the table that holds the value of the title. For example: In **onContentAfterSave** event, there are three parameters, one of them is $content which is a JTable for the saved content. This JTable object in `com_content` has the title value in a member variable called `title` and in `com_banners` in a member called `name`.
- **table_values** : This is a JSON like string contains two parameters "table_type" and "table_prefix". They are needed in some events which has **Primary Keys** of changed rows passed to the event. For example: **onContentChangeState** event has `$pks` parameter which is an array of the ids of the affected rows. To get the title of the content that changed its state, we need to know the JTable that can be used to retrieve such data from the database.
It's written like this `{"table_type":"Content","table_prefix":"JTable"}`