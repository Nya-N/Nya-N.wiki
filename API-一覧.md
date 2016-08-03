# ログイン情報取得
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/get_account                                                                                                              |
| method   | GET    |
| param    |  |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/get_account_get.json                                            |

# イベント一覧
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/event                                                                                                              |
| method   | GET    |
| param    | prev_id: このイベントID以前のイベント一覧を表示(ページング) next_id: このイベントID以降のイベント一覧を表示(ページング) |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/event_get.json                                            |

prev_id, next_id はページングに使う。next_id は次のページの最初のイベントのID。prev は前。

# 新規イベント投稿
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/event                                                                                                              |
| method   | POST    |
| param    | https://github.com/syo-sa1982/GoNTAkun/blob/master/src/js/model/event.js#L96-102 |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/event_post.json                                            |

id は 生成されたイベントID

# コメント投稿
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/comment                                                                                                              |
| method   | POST    |
| param    | https://github.com/syo-sa1982/GoNTAkun/blob/master/src/js/model/comment.js#L42-44 |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/comment_post.json                                            |

id は 生成されたコメントID

# イベント参加
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/join                                                                                                              |
| method   | POST    |
| param    | https://github.com/syo-sa1982/GoNTAkun/blob/master/src/js/model/join.js#L40-41 |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/join_post.json                                            |

id は 生成された参加ID

# イベント参加の削除
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/join/:join_id                                                                                                              |
| method   | DELETE    |
| param    | なし |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/join/1_delete.json                                            |

# コメントの削除
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/comment/:comment_id                                                                                                              |
| method   | DELETE    |
| param    | なし |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/comment/1_delete.json                                            |

# イベントの削除
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/event/:id                                                                                                              |
| method   | DELETE    |
| param    | なし |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/event/1_delete.json                                            |

# イベントの詳細の取得
|    |                                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------------------------|
| apiUrl   | /api/event/:id                                                                                                              |
| method   | GET    |
| param    | なし |
| format   | https://github.com/syo-sa1982/GoNTAkun/blob/master/public/api/event/1_get.json                                            |