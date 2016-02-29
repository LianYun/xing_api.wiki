API of [Xing](https://github.com/LianYun/xing/wiki/%E5%BA%94%E7%94%A8%E7%BC%96%E7%A8%8B%E6%8E%A5%E5%8F%A3%E4%BB%8B%E7%BB%8D)
===

### 概况

使用Scala编程语言编写实现，使用了两个主要的库：

+ [async-http-client](https://github.com/AsyncHttpClient/async-http-client)  
+ [lift-json](https://github.com/lift/framework/tree/master/core/json)

### 功能

获得相关的信息，提供登陆功能，推送新的会议到网站。


### 使用的例子

```
val xing = new Xing()

// conference
val confs: Future[List[Conference]]          = xing.getAllConferences(page)         // 没有默认为1
val conf1: Future[Conference]                = xing.getConference(conferenceId)     //
val conf1Topics: Future[List[Topic]]         = xing.getConfTopics(conferenceId)     //
val conf1City: Future[City]                  = xing.getConfCity(conferenceId)       //
val conf1Comments: Future[List[Comment]]     = xing.getConfComments(conferenceId)   //

// user
val user: Future[User]                       = xing.getUser(userId)                 //
val userConfeneces: Future[List[Conference]] = xing.getUserConfes(userId)           //
val userFollowed: Future[List[User]]         = xing.getUserFollowed(userId)         //
val userFollowers: Future[List[User]]        = xing.getUserFollowers(userId)        //

// comment
val comments: Future[List[Comment]]          = xing.getAllComments(page)            //

// login
val isLogin: Future[String]                  = xing.login(email, password)       
              // 会返回一个token对象
val attendees: Future[List[User]]            = xing.getConferenceAttendees(isLogin, conferenceId)   
              // 如果过期返回异常信息
val newConf: Future[Conference]              = xing.newConference(isLogin, conference)

// 其他
case class ExpireException extends Exception
case class WebsiteException(val code: Int, val message: String) extends Exception
case class Conference
case class User
case class Comment
case class City
case class Topic

```