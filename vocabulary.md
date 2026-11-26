# ポーズ指定語彙 N1〜N48 ― 観察から生まれた「効く指定」の言葉

ポーズ見本（立つ／中腰・しゃがむ／膝をつく／座る／寝る、各10ポーズ・計50ポーズ）を観察し、体の構造――どこで支えているか、骨盤がどう傾くか、胸と骨盤がどうねじれるか――を、画像生成AIへの英語の指定文に変換した語彙集です。各項目は実際の生成で試し、着地するかどうかを測ってあります。

## 使い方

- 各ポーズの指定は、この語彙を組み合わせて作ります。「支持の形（どの脚・膝・手で支えるか）」を土台に、「骨盤の傾き」「ねじれ」「脚の着き方」を重ねるのが基本の組み立てです。
- 角度は数値で書かないのが作法です（例：後傾は「約45度」と書かず、腰の反りで書く＝N16）。
- 判定は「成立／部分成立／不成立」の3段階。部分成立は、骨格は着地したが一部の要素が落ちた、という意味です。

## 実測の総合成績

50ポーズのうち44ポーズを、2つの体型（ちび体型・等身体型）×2つの素体条件（無地の素体／キャラクター）で全面実測しました（計176件）。残り6ポーズ（立つ-5／立つ-8／中腰-8／膝-5／座-7／寝-5）は先行試行で条件を絞って実測しています。

- 全体（176件）：成立 110件／部分成立 65件／不成立 1件
- 素体での実測（88件）：成立 53件／部分成立 34件／不成立 1件
- キャラクターでの実測（88件）：成立 57件／部分成立 31件／不成立 0件

体型別では、膝をつく系が最も安定し（素体で18件中15件が成立）、立つ・座る・寝る系は成立が半数前後でした。語彙は「骨格の指定」としては両方の体型で概ね再現性があります。

## 共通して落ちやすい要素（4種）

1. **「程度」の読み**：骨盤の傾き、背中の丸まり・後傾、前屈や上体起こしの深さは、指定しても弱く出るか中程度に留まりがちです。
2. **脚の非対称の具体形**：前後の脚で役割を分ける指定（片足は平ら・片足はつま先立ち等）、椅子から垂らす脚、後ろで交差させる方向は、読み分けられず均等な形に解消されがちです。
3. **等身体型の深しゃがみ**：「両足を平らに接地」と指定しても、かかとが浮いてつま先立ちにずれる癖があります（素体で3件）。逆に「つま先立ち」と指定した場合は、その形どおりに着地します。
4. **複合形の解消**：寝-4（仰向け＋膝を開いて交差）のような複合形は、より単純な形（横向き寝）に崩れることがあります。全176件で唯一の不成立がこのケースでした。

## 負の知見：「接地の否定」は言葉だけでは着地しない

「足を床から浮かせる」（N12）、「骨盤を床から浮かせる」（N14）といった、接地していないことを言葉で明示する指定は、どちらも実測で着地しませんでした。浮いているはずの足は全件で接地し、浮いているはずの骨盤は全件で床に座る形に解消しました。「浮かせ」は指定文だけでは作れない、というのが実測から得た結論です（つま先立ちのように、つま先自体は接地している形は問題なく着地します）。

## 体型で得意・不得意が逆転する

- **うつ伏せ系は等身体型が有利**：うつ伏せの3ポーズは等身では全件成立、ちびでは下腿上げの向きや胸の持ち上がりが落ちがちでした。
- **横向きの胎児型はちび体型が有利**：丸まって寝る形は、ちびでは丸まりが明確に出て、等身では緩く「くつろいだ横寝」に寄りました。
- 向きの分離（骨盤と胸で向きを変える指定、N18・N48）も、胴の長い等身体型で初めて明確に読めました。

## 系（シリーズ）ごとの着地メモ

共通構造を持つポーズは「系」として束ねてあります。各系の実測結果の要約です。

- **PT-X19 前屈系**（中腰-1・3・5・10、中腰-6は変種）：成立 12/20件。前屈の骨格（腰を折る＋骨盤を後ろへ突き出す）は再現性があります。落ちやすいのは前屈の深さ（約90度の指定が中程度に留まる）と、後ろ交差の方向。両手も床につける変種（中腰-6）が系の中で最も安定しました。
- **PT-X20 深しゃがみ系**（中腰-2・4・7・9、膝-9、座-8）：成立 18/24件。骨盤を低く落とす骨格は安定。落ちやすいのは「両足平らに接地」が等身でつま先立ちにずれる点と、前後足の分担の読み分け。
- **PT-X21 膝立ち系**（膝-1・2・3・4・6・7・8・10）：成立 27/32件。全系で最も安定し、膝位の支持語彙（N30〜N35）はほぼそのまま着地します。落ちたのは膝-4の「側屈＋前屈の混合」が直立に解消した点のみ。
- **PT-X22 床座り系**（座-1・3・4・5・6・9・10）：成立 16/28件。床座りの骨格と後ろ手の支持（N15）は安定。落ちやすいのは背中の丸まり・後傾など体幹の「程度」と、脚の非対称の具体形。
- **PT-X23 うつ伏せ系**（寝-2・3・6）：成立 7/12件。体型差が明瞭で、等身は6/6成立、ちびは1/6成立。落ちやすい要素はちび側に集中します（下腿上げの向き、脚の折り畳み、胸上げ）。
- **PT-X24 仰向け・半起き系**（寝-1・4・7・9・10）：成立 8/20件。全系で最も弱い系。仰向けの基本形と半起き上がりは概ね着地しますが、寝-4の複合形が両体型で崩れ、上体起こしの深さや段階的な捻れ（N48）も標本によって揺れます。
- **PT-X25 横向き寝系**（寝-5・8）：寝-5は等身が成立相当・ちびが部分成立。寝-8（胎児型）は成立 2/4件で、丸まりはちび 2/2 成立・等身 0/2 と、うつ伏せ系と逆の体型傾向を示しました。

---

## 語彙リスト

### 重心軸と骨盤（立つ-5・8・中腰-8ほかの観察から）

- **N1 骨盤は支持足の真上に乗る**："the pelvis sits directly above the supporting foot"（観察：立つ-5・7・8・9）
- **N2 重心軸は支持足の真上にほぼ垂直**："the body axis nearly vertical above the supporting foot, only the chest leaning slightly forward"（観察：立つ-5・7）
- **N3 前傾軸（頭が足より前、骨盤はかかと側に残る）**："the head reaches forward beyond the feet while the pelvis stays back over the heels, the axis leaning forward"（観察：中腰-3・10）
- **N4 骨盤の傾き（支持側の腰が高く、遊脚側の腰が下がる）**："the pelvis tilted with the hip on the supporting side higher and the hip on the free side lower"（観察：立つ-5・7・8・9）
- **N5 骨盤の前傾**："the pelvis tilted forward, its front edge pushed forward"（観察：立つ-5・6・10、中腰全般）
- **N6 骨盤の傾き＋回転**："the pelvis tilted and rotated, the supporting side higher, the other side lower and swung back"（観察：中腰-8）
- **N7 胸と骨盤のねじれ差（浅い）**："the chest twisted slightly against the pelvis"（観察：立つ-5・7）
- **N8 胸と骨盤のねじれ差（深い）**："the chest twisted deeply to the figure's left against the pelvis"（観察：立つ-8）
- **N9 肩ラインを骨盤と対で左右まで名指す**："the shoulder line tilted opposite to the pelvis, the figure's right shoulder higher and the left shoulder lower"（観察：立つ-5・9）
- **N10 前で交差＋つま先立ちで添える**："the free leg crossed in front of the supporting leg, knee bent, resting on tiptoe with the heel raised"（観察：立つ-8・9、中腰-10）

### 支持点の組み立てと体幹の分離（膝・座・寝の観察から）

- **N11 三点支持の三角形**："sharing the weight with the back foot so the weight rests on the triangle of the back foot, the front hand and the pelvis"（観察：膝-5）
- **N12 浮く遊脚（接地の否定）**："the foot lifted clear of the floor, the sole of the foot facing backward"（観察：膝-5）※実測では着地せず（負の知見）
- **N13 骨盤と胸の向きの分離（膝位）**："the chest faces forward while the pelvis angles away, the spine twisted strongly between them"（観察：膝-5）
- **N14 骨盤の浮き（接地の否定）**："the pelvis lifted clear of the floor and touching nothing, held in the air"（観察：座-7）※実測では着地せず（負の知見）
- **N15 後手支持**："the arm stretched straight down behind the body with the hand flat on the floor, sharing the weight with both feet"（観察：座-7）
- **N16 後傾は腰の反りで書く**："the upper body leaning far back, the spine arched at the waist"（観察：座-7）
- **N17 側臥の接地列挙**："lying on its left side, the side of the pelvis, thigh and shoulder resting on the floor"（観察：寝-5）
- **N18 骨盤と胸の向きの分離（臥位）**："the pelvis facing fully sideways while the chest opens toward the viewer, the trunk twisted between the pelvis and the chest"（観察：寝-5）
- **N19 上下脚の非対称**："the upper leg bent with the knee brought forward in front of the body, the lower leg stretched out straight beneath it"（観察：寝-5）

### 均等支持と添え脚（立位）

- **N20 両脚均等支持・直立**："standing upright with weight evenly on both legs, feet together, the pelvis level, the spine straight"（観察：立つ-1・4）
- **N21 添え脚・接地**："the free leg resting beside the supporting leg, the knee loose, the foot flat on the ground"（観察：立つ-3）
- **N22 後方つま先添え**："the back leg bent at the knee, resting behind on tiptoe with the heel raised"（観察：立つ-6、中腰-9）※つま先は接地しており、接地の否定ではない
- **N23 側屈・伸び方向**："the spine bending slightly sideways as the body lengthens upward along the axis"（観察：立つ-9）
- **N24 上背部の丸まり＋頭の前倒し**："the upper back rounded with the head dropped forward, gaze down at the ground"（観察：立つ-10）

### 前屈としゃがみ（中腰）

- **N25 ヒンジ前屈＋骨盤後方突出**："bending forward at the hips, the pelvis pushed back, the back rounded as the trunk folds forward"（観察：中腰-1・3・10）
- **N26 深しゃがみ**："squatting deeply with both knees bent deeply and both feet flat on the floor, the pelvis lowered close to the heels"（観察：中腰-2・4・7、膝-9。座-8はつま先立ち変種）
- **N27 膝開き**："the knees opened wide apart"（観察：中腰-4・7、座-4・6）
- **N28 中前傾・背まっすぐ**："the trunk leaning forward about halfway, the spine kept nearly straight"（観察：中腰-5）
- **N29 両手床支持・前屈**："both arms stretched straight down with both hands placed flat on the floor, sharing the weight with the feet"（観察：中腰-6。中腰-7は片手変種）

### 膝位の支持

- **N30 両膝立ち・直立**："kneeling upright on both knees with both shins flat on the floor behind, the pelvis above the knees, the trunk upright"（観察：膝-1）
- **N31 片膝立ちランジ**："kneeling in a lunge, one leg in front with the knee raised and the foot flat on the floor, the other knee on the floor with the shin stretched back along the floor"（観察：膝-2・8。膝-4は体幹の側屈＋前屈が混ざる変種）
- **N32 四つん這い**："on all fours, both knees on the floor directly under the pelvis, both hands placed flat on the floor, the back held horizontal"（観察：膝-3）
- **N33 両膝接地・前後開き**："kneeling with both knees on the floor opened front and back, one knee placed forward, the other leg folded with the shin stretched back"（観察：膝-6）
- **N34 かかと座り**："the pelvis lowered to rest on the heels, both shins flat on the floor behind"（観察：膝-7）
- **N35 膝＋片手支持・前折れ**："kneeling on both knees with one arm stretched straight down and the hand placed flat on the floor, sharing the weight with the knees, the trunk folded forward, the pelvis high above the knees"（観察：膝-10）

### 座位の支持

- **N36 床座り・膝立て・前丸まり**："sitting on the floor with both knees raised and both feet flat on the floor, the pelvis resting on the floor, the trunk leaning forward with the spine rounded"（観察：座-1・4・10）
- **N37 椅子座り・非対称**："sitting on a chair, one foot flat on the floor, the other leg lowered with the foot hanging down below the seat"（観察：座-2）
- **N38 あぐら**："sitting cross-legged on the floor, the shins crossed in front, the trunk upright"（観察：座-3）
- **N39 片脚伸ばし床座り**："sitting on the floor with one leg stretched straight forward, the other leg folded beneath the thigh, the pelvis tilted back"（観察：座-5。座-10は膝立てとの複合）
- **N40 片脚横伸ばし**："one leg stretched straight out to the side with the sole showing"（観察：座-9）

### 臥位の支持と体幹

- **N41 仰向け・膝立て**："lying on the back with both knees raised and both feet flat on the floor, the spine nearly flat"（観察：寝-1・4・9）
- **N42 うつ伏せ基本**："lying face down, both legs stretched back with the soles facing up, the arms bent forward with the hands beside the face, the head turned to one side"（観察：寝-2・3・6）
- **N43 下腿上げ・うつ伏せ**："one leg bent at the knee with the lower leg raised upward, the sole facing up"（観察：寝-3。寝-6は両脚）
- **N44 前腕支持・胸上げ**："both forearms resting flat on the floor, lifting the chest up"（観察：寝-6）
- **N45 半起き上がり・後傾**："half-risen from the floor, the pelvis on the floor with both knees raised and both feet flat, the trunk leaned back"（観察：寝-7・10）
- **N46 側臥・胎児型**："curled on its side, both knees drawn up deeply, the spine rounded in a C curve"（観察：寝-8。接地列挙はN17を併用）
- **N47 上体起こし・前屈**："the upper body raised and curled forward with the spine flexed"（観察：寝-9）
- **N48 段階的な捻れ**："the twist increasing in stages from the pelvis to the chest to the head"（観察：寝-10）
