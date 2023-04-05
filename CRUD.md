![image](https://user-images.githubusercontent.com/83990943/229956733-a8b156a3-ebc6-45e7-962c-4590911e61f4.png)

“CRUD”는 대부분의 애플리케이션의 기본적인 데이터 처리 기능들 네가지, Create(생성), Read(조회), Update(갱신), Delete(삭제)의 준말. HTTP request method로 풀이를 하자면

C = Create | POST
R = Read | GET
U = Update | PUT or PATCH
D = Dlete | DELETE

```javascript
// CRUD

    const pathname = url.parse(req.url, true).pathname;
    let subContent = "";
    let title = ""
    if (pathname == "/create") {
      subContent = `<form action="create_process" method="post">
        <p><input type="text" name="title" placeholder="title"/></p>
        <p><textarea name="description" placeholder="description"></textarea></p>
        <p><input type="submit"/> </p>
      </form>`;
    }

    const template = `
        <!DOCTYPE html>
        <html lang="en">
            <head>
                <meta charset="UTF-8">
                <title> 급식메뉴 </title>
            </head>
            <body>
                <h1><a href="/">급식메뉴</h1>
                ${fileListText}
                <br>
                ${fileDataString}
                <br>
                <a href="create">create</a>
                <a href="/update?id=${title}">update</a>
                ${subContent}
            </body>
        </html>
        `;
```