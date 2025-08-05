### Message Format – Slack, Email, and User Prompt

When a detection is triggered, a message is sent that includes the following structured details:

- **Title**: Brief name or type of detection (e.g., Lazagne (SDAR-ERD))
- **Time**: The event timestamp in Unix epoch format
- **Computer Name**: Hostname of the affected machine (e.g., desktop-9r1ctfb)
- **Source IP Address**: Internal IP from which the event originated (e.g., 10.0.2.15)
- **Username**: The user logged into the affected system
- **File Path**: Path of the executable detected on disk
- **Command Line**: Full command used to execute the process
- **Sensor ID**: Unique ID of the endpoint sensor
- **Detection Link**: Direct link to the detection in the LimaCharlie web console
- **Isolation Status**: Displays whether the machine was isolated (based on user decision)

These fields are dynamically populated in:
- Slack alerts
- Email notifications
- Tines user prompts

Note: The order of the fields can be adjusted as needed.