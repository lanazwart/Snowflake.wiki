In this example, Kishore is a data engineer, setting up a Snowpipe in Snowflake using AWS

![image](https://github.com/user-attachments/assets/b4595f9c-d82a-4765-b068-630bfaa49a87)

He goes to SNS and creates a topic called dngw_topic. 

![image](https://github.com/user-attachments/assets/f8e041ee-ab45-4c85-9779-6844cdf551ec)

He then goes to the bucket and sets up an Event Notification. The notification is called "a_new_file_is_here." Any time a PUT is run that puts a new file in the bucket, an event notification will be generated. 

![image](https://github.com/user-attachments/assets/4a21bf73-56d1-4768-b46d-03299f5a33ef)

What will happen with that notification after it is generated?   It will be **sent to to the SNS Topic** named dngw_topic. 
![image](https://github.com/user-attachments/assets/f3325b47-3722-4175-ad94-5879e0a92736)

If you'd like to see the above steps, live, [this video by YouTuber QuikStarts is short and full of helpful information](https://www.youtube.com/watch?v=RjSW75YsBMM&t=1096s)

Kishore Gets an SNS IAM Policy and Adds it to His Topic

![image](https://github.com/user-attachments/assets/b5243e76-443e-47ca-a022-116f9fde41db)

Kishore ran the command above and Snowflake sent back a policy for him. The policy looks like gibberish at first, but it's pretty simple.

It just says that a User (a Service Account, actually) is allowed to subscribe to the dngw_topic.

When setting up a Snowpipe in your own account (later) you may want to generate a policy like this that you can then copy into a topic but you should not do this step for this Workshop.  

![image](https://github.com/user-attachments/assets/ad1c4ca8-cf34-48d0-960d-6c8a74009e91)

Kishore goes back in to AWS and copies the policy into the dngw_topic. 

![image](https://github.com/user-attachments/assets/5abfbd0c-4b9f-4cbd-ab6c-9f4aae38e4c3)

He has a few edits to make since he doesn't want to replace the whole policy, he just wants to add a section to it.

![image](https://github.com/user-attachments/assets/86e83545-d8c5-43f4-bec7-221a7899b55d)

Kishore goes back to his Snowflake account and finally runs the command to create a Snowpipe. The AWS_SNS_TOPIC property is a lynchpin and it works like magic behind the scenes. 

![image](https://github.com/user-attachments/assets/b5a45c9a-6754-447a-8c06-ebe7aa90fed1)

After the PIPE is created, Kishore runs a command to get a look at his PIPE. 

![image](https://github.com/user-attachments/assets/810af475-3c92-4e5f-8f66-fae50efb540e)
The PIPE returns an interesting Key/Value Pair. The Key is "Notification Channel Name" and for Kishore, the value ends in u8Pg. He looks in his AWS Console and notices that his topic has a new subscription and the endpoint property matches the Notification Channel Name for his Snowpipe. His Snowpipe is complete!! 

Now that Kishore has set up an SNS Topic and a Bucket event notification (okay, it was really the Snowflake Ed Services team that set it up, but let's pretend), you and other workshop learners can just run the CREATE PIPE step!!

![image](https://github.com/user-attachments/assets/2b0db21f-2138-4abc-bd3f-dabd5455ac91)

Each of you will run the same CREATE PIPE Statement, with the same SNS Topic value, and Voila! you will have a working Snowpipe!

Now create the Snowpipe with SQL
`CREATE OR REPLACE PIPE PIPE_GET_NEW_FILES`
`auto_ingest=true`
`aws_sns_topic='arn:aws:sns:us-west-2:321463406630:dngw_topic'`
`AS `
`COPY INTO ED_PIPELINE_LOGS`
`FROM (`
    `SELECT `
    `METADATA$FILENAME as log_file_name `
  `, METADATA$FILE_ROW_NUMBER as log_file_row_id `
  `, current_timestamp(0) as load_ltz `
  `, get(,'datetime_iso8601')::timestamp_ntz as DATETIME_ISO8601`
  `, get(,'user_event')::text as USER_EVENT`
  `, get(,'user_login')::text as USER_LOGIN`
  `, get(,'ip_address')::text as IP_ADDRESS    `
  `FROM @AGS_GAME_AUDIENCE.RAW.UNI_KISHORE_PIPELINE`
`)`
`file_format = (format_name = ff_json_logs);`


