The local file sinks outputs files to LogFiles folder when deployed to Azure WebSites. And you could easily access the counter data through the `Advanced` tools for both Windows and Linux hosts.

Here's a quick guidance:

1. Visit the Advanced tools in Azure Portal

    ![image](https://user-images.githubusercontent.com/3674549/225764492-f67bca19-a7b7-4a7b-9662-980885fb56be.png)

1. For Linux:

    1. Click the `Files` link in the environment page:

        ![image](https://user-images.githubusercontent.com/3674549/225764683-31d92d75-c600-459c-9194-3d142ec9e837.png)

    1. Find the `LogFiles` entry, and click on the `href`:

        ![image](https://user-images.githubusercontent.com/3674549/225764905-34899b16-b7e6-4ecd-9f31-ce89bb20dc47.png)

    1. Find the `Application` entry, and click on the `href`:

        ![image](https://user-images.githubusercontent.com/3674549/225765039-47fd13cb-13f9-41e4-906c-7f7d9a474ff1.png)

    1. Click to download the `csv` file:

        ![image](https://user-images.githubusercontent.com/3674549/225765192-09931a96-a07e-41e7-8604-18c588d4b665.png)

    Analyze the result.

1. For Windows:

    Similar steps could be taken as on Linux. Here's an alternative:

    1. Go to Debug console

    1. Navigate to `LogFiles/Application`

    1. Edit or download the file

        ![image](https://user-images.githubusercontent.com/3674549/225766850-f1e02368-fca1-4c00-8755-bbd6e65e7fa8.png)




        





