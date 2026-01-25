<!DOCTYPE html>
<html>
<body>
    <div id="result">Waiting for flag...</div>
    <script>
        fetch(`http://127.0.0.1:9000/flag`)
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
