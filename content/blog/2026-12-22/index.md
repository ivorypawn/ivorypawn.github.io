---
title: "チャットログ形式記事"
date: 2026-12-22T01:32:03+09:00
draft: true
layout: "chat"
description: ""
tags: []
speakers:
  me:
    name: "Takahashi"
    role: "Author"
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

シンプルなチャットログライク記事テンプレートを生成した。

---

{{< chat-turn speaker="me" >}}
最初のメッセージです。空行で段落を分けると、それぞれの段落が個別の吹き出しになります。
{{< /chat-turn >}}

{{< chat-turn speaker="assistant" >}}
Assistant です。左寄せの吹き出しとして表示されます。

インラインコード `hugo new --kind chat` や数式 $e^{i\pi} + 1 = 0$ もそのまま書けます。
{{< /chat-turn >}}

{{< chat-note >}}
場面の切り替えや補足メモには chat-note を使えます
{{< /chat-note >}}

{{< chat-turn speaker="agent" >}}
Agent です。アイコンの色は `theme`（`blue` / `amber` / `green` / `purple` / `rose` / `slate`）や `avatar_bg` / `avatar_color`、あるいは画像ファイル（`avatar`）で指定できます。
{{< /chat-turn >}}

---

悪くない。
