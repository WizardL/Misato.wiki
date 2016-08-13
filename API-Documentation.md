# API Documentation
Welcome to the Misato API wiki page!

## Work In Progress, please refer to the `stability` badge
| Badge | Description |
| ----- | ----------- |
| ![](https://img.shields.io/badge/stability%20-WIP-red.svg?style=flat-square) | this specs is working in progress, or feature that are nice to have, and we are not implement it yet !
| ![](https://img.shields.io/badge/stability%20-draft-yellow.svg?style=flat-square) | this spec is pending, waiting to be merged in our codebase |
| ![](https://img.shields.io/badge/stability%20-stable-green.svg?style=flat-square) | this spec is stable, basically will not change |

- [Post to Facebook](#post-to-facebook)
  - [Post message to Facebook](#post-message-to-facebook-apiv1post-message)
  - [Reply message to specified post](#reply-message-to-specified-post-apiv1reply-messagepostid)

## Post to Facebook

#### Post message to Facebook `/api/v1/post-message`
![](https://img.shields.io/badge/stability%20-draft-yellow.svg?style=flat-square)
![](https://img.shields.io/badge/methods%20-POST-blue.svg?style=flat-square)
The message theme is predefined and will be rendered in backend, and post to facebook in certain time interval.
```json
{
  "message": "今天大好天气我竟然要在家补文档!",
  "message-theme": "Swagness"
}
```
If success, it will return:
```json
{
  "success": true,
  "id": "post id",
  "countdown":"Hr:Min:Sec.Millisec"
}
```

***

#### Reply message to specified post `/api/v1/reply-message/:postid`
![](https://img.shields.io/badge/stability%20-draft-yellow.svg?style=flat-square)
![](https://img.shields.io/badge/methods%20-POST-blue.svg?style=flat-square)
Reply message using the predefined role.
```json
{
  "reply-message": "我说啊，你比我还好多了。",
  "using-role": "学霸"
}
```
If success, it will return:
```json
{
  "success": true,
  "facebook_post": "facebook_post_id_link"
}
```