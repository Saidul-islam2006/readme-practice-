<!-- This is markdown comment like html  -->

This is normal text  
 another line added

## Horizontal line

---

</br>

### italic text

<i>THis is italic </i>

_This is italic_

</br>

### Bold text

<b>This is bold </b>

**This is _italic_ markdown systex to make a text bold**

**This is bold**

</br>

### strikethrough

</br>

### single line code

` console.log ("hello world ")`

` #head{ background-color:red ; }`

`<p>Thi is para </p>`

</br>

### Multiple line code :

```javascript
const useData = async () => {
  let response = await fetch('https://jsonplaceholder.typicode.com/posts/1');
  if (!response.OK) {
    throw new error(`${response.status}$ And ${responce.text}`);
  }
  let data = await responce.json();
  return data;
};
```

</br>

## List :

### order list :

1. value 1
   1. this is insider or value 1.1
   2. this is value 1.2

2. value 2
   1. value 2.1
   2. value 2.2
3. value 3

</br>

### unorderd list :

- item 1
- item 2
- item 3
  - item 3.1
  - item 3.2
  - item 3.3
- item 4

### check list

- [*] namz
- [*] wake up eary
- [*] don't sleep at noon
- []empty cheklist

</br>

### Link :

#### automatic link :

<a href="https://www.youtube.com" target="_blank" rel="noopener noreferrer" >
make link with raw HTML : </a>

</br>

#### Disable link

`https://www.youtube.com`

### make a link markdown way

---

<!-- [Facebook](https://www.facebook.com)
 [Youtube](https://www.youtube.com)
 [GitHub](https://github.com/dashboard) -->

### create link new way imean first keep all the link one place that with only name we access all the links with their name

[Facebook][facebook]

[Youtube][youtube]  
[GitHub][myGitHubAccount]

<!-- If wnat to add lot's of like one tiem then separate all the url  -->

#### separate all the url for making link

[youtube]: https://www.youtube.com
[facebook]: https://www.facebook.com
[myGitHubAccount]: https://github.com/dashboard

### Markdown Image

<!-- ![bird image ](./images/book.jpg) -->

<p> For use heigh and weight in image then need to use raw HTML syntex</p>

<img src="./images/book.jpg"  title="book image" height="200px"  />

## make a take with markdown sysntex

| name          | age | gpa  |
| ------------- | --- | ---- |
| saidul islam  | 22  | 4.5  |
| lovna sharker | 22  | 4.34 |
| anisul islam  | 32  | 4.5  |
