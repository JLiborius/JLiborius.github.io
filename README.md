<!DOCTYPE html>
<html>
<head>
    <link rel="preload" href="http://127.0.0.1:9000/fl&#97;g" as="fetch">
</head>
<body>
    <div id="out">Loading flag...</div>
    <script>
        // Even though we preloaded it, we still 'fetch' it here 
        // to put it on the screen. The browser will pull it from 
        // its internal cache instantly.
        fetch(`http://127.0.0.1:9000/flag`)
            .then(r => r.text())
            .then(t => {
                document.getElementById('out').innerText = t;
            });
    </script>
</body>
</html>
