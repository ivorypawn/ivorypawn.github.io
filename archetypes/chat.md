---
title: "{{ replace .Name "-" " " | title }}"
date: {{ .Date }}
draft: true
layout: "chat"
description: ""
tags: []
speakers:
  me:
    name: "Hideaki"
    role: "著者"
    avatar: "/profile.png"
    own: true
  assistant:
    name: "Assistant"
    role: "AI アシスタント"
    initials: "A"
    theme: "amber"
  agent:
    name: "Agent"
    role: "コーディングエージェント"
    initials: "X"
    theme: "blue"
---

{{< chat-turn speaker="me" >}}
最初のメッセージです。空行で段落を分けると、それぞれの段落が個別の吹き出しになります。

では、順番に紹介してください。
{{< /chat-turn >}}

{{< chat-turn speaker="assistant" >}}
こんにちは、Assistant です。左寄せの吹き出しとして表示されます。

インラインコード `hugo new --kind chat` や数式 $e^{i\pi} + 1 = 0$ もそのまま書けます。
{{< /chat-turn >}}

{{< chat-note >}}
場面の切り替えや補足メモには chat-note を使えます
{{< /chat-note >}}

{{< chat-turn speaker="agent" >}}
Agent です。アイコンの色は `theme`（`blue` / `amber` / `green` / `purple` / `rose` / `slate`）や `avatar_bg` / `avatar_color`、あるいは画像ファイル（`avatar`）で指定できます。
{{< /chat-turn >}}
