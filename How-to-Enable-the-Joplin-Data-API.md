## Summary

Turn on the Joplin Data API in Joplin Desktop for Windows, so your own scripts and apps can read and create notes. The Data API is part of the Web Clipper service, so you turn on that service.

## Prerequisites

- Joplin Desktop is installed and open on your computer.
- You have a web browser, such as Chrome or Edge.

## Steps

1. On the menu bar, open **Tools**, then select **Options**.
   The options open.
2. In the list on the left, select **Web Clipper**.
   The Web Clipper options appear.

<img width="900" alt="The Web Clipper options in Joplin Desktop. Under Step 1: Enable the clipper service, the text says the service is not enabled, and the Enable Web Clipper Service button appears below it" src="https://github.com/user-attachments/assets/7e8ca90a-1949-4922-87ad-e817c9f8c069" />

*Figure 1. The Web Clipper options, before you enable the service.*

3. Under **Step 1: Enable the clipper service**, click **Enable Web Clipper Service**.
   The status changes to **Status: Started on port**, followed by the port number, usually **41184**. If Windows Firewall asks, allow Joplin to listen on this port.
4. Note the port number in the status. It's usually **41184**, but if that port is in use, Joplin uses another one.
5. Under **Advanced options**, click **Copy token** next to **Authorization token**.
   Joplin copies your token and shows the message **Token has been copied to the clipboard!**
6. In your browser's address bar, enter `http://localhost:41184/notes?token=`, and paste your token at the end. If your port is different, use your port number instead of `41184`.
7. Press **Enter**.
   Your browser shows a list of your notes in JSON format.

<img width="900" alt="A browser window showing a list of notes in JSON format, with the id, parent_id, title, and deleted_time of each note, and has_more set to false at the end" src="https://github.com/user-attachments/assets/eccbbd67-9221-46f6-93ab-1e57d60eb9c3" />

*Figure 2. Your notes, as the Data API returns them.*

> **Note:** Keep your token private. Anyone who has it can read and change your notes while Joplin is running. If you think someone else has it, click **Renew token**.

## Result

The Data API runs at `http://localhost:41184`, or on the port shown in the Web Clipper options, while Joplin Desktop is open. Your scripts and apps can now use it with your token. For the endpoints, see the [Joplin Data API Reference](https://app.swaggerhub.com/apis/freelance-38c-f17/Joplin-Data-API/1.0.0) on SwaggerHub.

## Example

After you enable the Data API, you send a `POST /notes` request from PowerShell to create a note named **Week 2 Notes** in the **Software Documentation** notebook. The note appears in Joplin straight away, as in Figure 3.

<img width="900" alt="Joplin Desktop with the Week 2 Notes note selected at the top of the notes list. The editor shows the heading Week 2 and the text API documentation describes endpoints, parameters, and responses" src="https://github.com/user-attachments/assets/e4fe5d5a-48cb-4200-880a-4ecfa039c785" />

*Figure 3. The Week 2 Notes note, created with the Data API.*

## Related topics

- [[What Is Joplin]]
- [[How to Create a Note]]
- [Joplin Data API Reference (SwaggerHub)](https://app.swaggerhub.com/apis/freelance-38c-f17/Joplin-Data-API/1.0.0)