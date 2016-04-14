# イベント一覧
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/event                                                                                                              |
| method   | GET    |
| param    | prev_id: このイベントID以前のイベント一覧を表示(ページング) next_id: このイベントID以降のイベント一覧を表示(ページング) |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/event_get.json                                            |
| repouser | user name which has repository                                                                                          |
| reponame | repository name                                                                                                         |

prev_id, next_id はページングに使う。next_id は次のページの最初のイベントのID。prev は前。

