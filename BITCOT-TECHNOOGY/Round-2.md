# BITCOT TECHNOLOGY - backend interview questions - Technical Interview
# (30-06-2026)



## 1. sql questions

1.Write a SQL query to fetch all posts created by a particular user using the username.

```sql

SELECT
    p.id,
    p.title,
    p.content,
    u.id AS user_id,
    u.username,
    u.email
FROM post AS p
JOIN user AS u
ON p.user_id = u.id;

```

2.Write a SQL query to fetch only the post title, post content, username, and email for all posts created by a particular user.

```sql

SELECT
    p.title,
    p.content,
    u.username,
    u.email
FROM post AS p
JOIN user AS u
ON p.user_id = u.id
WHERE u.username = 'Sharifa';

```

## 2. Node.js Coding Questions

1. write a callback function.
    ```js
    function callback(error, result) {
        if (error) {
            console.error(error);
        } else {
            console.log(result);
        }
    }

    ```

2. write a function for async/await.

    ```js
    async function asyncFunction() {
        try {
            const result = await fetch('https://api.example.com/data');
            const data = await result.json();
            console.log(data);
        } catch (error) {
            console.error(error);
        }
    }
    ```


## 3. Technical Interview Questions

1. what is microservices ?
2. what is scopes ?
3. what is a middleware ?
4. What npm package do you use in your project?
5. difference between mongodb and sql ?
6. difference between authentication and authorization ?
7. how many cloud services do you use in your project ?
8. why docker is used in your project ?
9. did you do caching in your project ?
10. what is AWS ?
11. what is S3 and what is it used for ?
12. how many AWS services do you use in your project ?
13. what is EC2 ?
14. What is meant by real time execution in your online Compiler?
15. how  the password encryption in your project ?
16. which npm package do you use for password encryption ?
17. give few ORM you have used?
18. what are the packages you use for authentication?
19. Why did you choose WebSockets for your project?
20. How the data flow read in your project? from compiler to backend?
21. four fundamental types of streams in Node.js?
22. In your project , the data is chunked by itself.
23. Explain the RAG chatbot project architecture.
24. which llm are you using in your project?
25. how the RAG pipeline works in your project?
26. how do you use AI Efficiently  and  which llm are you using for developing?
27. Is any project is fully build with AI?