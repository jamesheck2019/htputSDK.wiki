Welcome to the htputSDK wiki!

`Download`
[https://github.com/jamesheck2019/htputSDK/releases](https://github.com/jamesheck2019/htputSDK/releases)<br>
<br>
[![NuGet version (BlackBeltCoder.Silk)](https://img.shields.io/nuget/v/DeQmaTech.htputSDK.svg?style=plastic)](https://www.nuget.org/packages/DeQmaTech.htputSDK/)


# Code simple:
```vb.net
Dim clnt As htputSDK.IClient = New htputSDK.HClient()
Dim RSLT = Await clnt.CreateNewPage(RichTextBox1.Text, htputSDK.utilitiez.SentType.String, TextBox1.Text, nothing, nothing, nothing)
Dim RSLT = Await clnt.DeletePage(TextBox3.Text, TextBox2.Text, nothing, nothing)
Dim RSLT = Await clnt.ReplacePage(TextBox4.Text, RichTextBox2.Text, htputSDK.utilitiez.SentType.String, TextBox5.Text, nothing, nothing, nothing)
Dim RSLT = Await clnt.AppendPage(TextBox7.Text, (Environment.NewLine & RichTextBox3.Text), htputSDK.utilitiez.SentType.String, TextBox6.Text, nothing, nothing, nothing)
Await clnt.Download(TextBox8.Text, "C:\FileName.html", nothing, nothing, nothing)
```