<HTML>
<HEAD>
<META name="description"
	content="Violet UML Editor cross format document" />
<META name="keywords" content="Violet, UML" />
<META charset="UTF-8" />
<SCRIPT type="text/javascript">
	function switchVisibility() {
		var obj = document.getElementById("content");
		obj.style.display = (obj.style.display == "block") ? "none" : "block";
	}
</SCRIPT>
</HEAD>
<BODY>
	<SCRIPT id="content" type="text/xml"><![CDATA[<ClassDiagramGraph id="1">
  <nodes id="2">
    <ClassNode id="3">
      <children id="4"/>
      <location class="Point2D.Double" id="5" x="750.0" y="240.0"/>
      <id id="6" value="fd0f1fdc-bf02-41b6-aa40-01693b7c7e22"/>
      <revision>1</revision>
      <backgroundColor id="7">
        <red>255</red>
        <green>255</green>
        <blue>255</blue>
        <alpha>255</alpha>
      </backgroundColor>
      <borderColor id="8">
        <red>0</red>
        <green>0</green>
        <blue>0</blue>
        <alpha>255</alpha>
      </borderColor>
      <textColor reference="8"/>
      <name id="9" justification="1" size="3" underlined="false">
        <text>Property</text>
      </name>
      <attributes id="10" justification="0" size="4" underlined="false">
        <text>type:string
description:string
size:float
latitude : float
longitude: float
available:boolean
price:float
valid:boolean
</text>
      </attributes>
      <methods id="11" justification="0" size="4" underlined="false">
        <text></text>
      </methods>
    </ClassNode>
    <ClassNode id="12">
      <children id="13"/>
      <location class="Point2D.Double" id="14" x="260.0" y="240.0"/>
      <id id="15" value="cd4dca7f-e449-49b3-9e55-769ab184bec2"/>
      <revision>1</revision>
      <backgroundColor reference="7"/>
      <borderColor reference="8"/>
      <textColor reference="8"/>
      <name id="16" justification="1" size="3" underlined="false">
        <text>User</text>
      </name>
      <attributes id="17" justification="0" size="4" underlined="false">
        <text>firstName:string
lastName:string
username:string
password:string
valid:boolean
email:string
phone:string
dob:Date
created:Date
updated:Date
role:Role</text>
      </attributes>
      <methods id="18" justification="0" size="4" underlined="false">
        <text></text>
      </methods>
    </ClassNode>
    <ClassNode id="19">
      <children id="20"/>
      <location class="Point2D.Double" id="21" x="550.0" y="500.0"/>
      <id id="22" value="6ea3d3d7-b23a-4264-ad7f-d02fed96562c"/>
      <revision>1</revision>
      <backgroundColor reference="7"/>
      <borderColor reference="8"/>
      <textColor reference="8"/>
      <name id="23" justification="1" size="3" underlined="false">
        <text>&lt;&lt;enumeration&gt;&gt;
Role</text>
      </name>
      <attributes id="24" justification="0" size="4" underlined="false">
        <text>admin
customer
owner</text>
      </attributes>
      <methods id="25" justification="0" size="4" underlined="false">
        <text></text>
      </methods>
    </ClassNode>
    <ClassNode id="26">
      <children id="27"/>
      <location class="Point2D.Double" id="28" x="750.0" y="0.0"/>
      <id id="29" value="365427e4-54ce-472f-8268-10fcd571b313"/>
      <revision>1</revision>
      <backgroundColor reference="7"/>
      <borderColor reference="8"/>
      <textColor reference="8"/>
      <name id="30" justification="1" size="3" underlined="false">
        <text>Rate</text>
      </name>
      <attributes id="31" justification="0" size="4" underlined="false">
        <text>stars:int</text>
      </attributes>
      <methods id="32" justification="0" size="4" underlined="false">
        <text></text>
      </methods>
    </ClassNode>
    <ClassNode id="33">
      <children id="34"/>
      <location class="Point2D.Double" id="35" x="520.0" y="40.0"/>
      <id id="36" value="e10726d8-8c9c-411b-83dd-ff4d68164cf8"/>
      <revision>1</revision>
      <backgroundColor reference="7"/>
      <borderColor reference="8"/>
      <textColor reference="8"/>
      <name id="37" justification="1" size="3" underlined="false">
        <text>Review</text>
      </name>
      <attributes id="38" justification="0" size="4" underlined="false">
        <text>rate:Rate
text:string
created:date</text>
      </attributes>
      <methods id="39" justification="0" size="4" underlined="false">
        <text></text>
      </methods>
    </ClassNode>
    <ClassNode id="40">
      <children id="41"/>
      <location class="Point2D.Double" id="42" x="990.0" y="300.0"/>
      <id id="43" value="19362ff2-2523-445c-acbb-435f977121d4"/>
      <revision>1</revision>
      <backgroundColor reference="7"/>
      <borderColor reference="8"/>
      <textColor reference="8"/>
      <name id="44" justification="1" size="3" underlined="false">
        <text>attachment</text>
      </name>
      <attributes id="45" justification="0" size="4" underlined="false">
        <text>title:string
type:string
url:string</text>
      </attributes>
      <methods id="46" justification="0" size="4" underlined="false">
        <text></text>
      </methods>
    </ClassNode>
  </nodes>
  <edges id="47">
    <AggregationEdge id="48">
      <start class="ClassNode" reference="3"/>
      <end class="ClassNode" reference="12"/>
      <startLocation class="Point2D.Double" id="49" x="60.0" y="80.0"/>
      <endLocation class="Point2D.Double" id="50" x="50.0" y="130.0"/>
      <transitionPoints id="51">
        <Point2D.Double id="52" x="530.0" y="240.0"/>
      </transitionPoints>
      <id id="53" value="da3c8fff-b0a9-45b8-8cae-207301530273"/>
      <revision>1</revision>
      <bentStyle name="STRAIGHT"/>
      <startLabel>0..*</startLabel>
      <middleLabel>owns</middleLabel>
      <endLabel>1 </endLabel>
    </AggregationEdge>
    <AssociationEdge id="54">
      <start class="ClassNode" reference="12"/>
      <end class="ClassNode" reference="3"/>
      <startLocation class="Point2D.Double" id="55" x="90.0" y="170.0"/>
      <endLocation class="Point2D.Double" id="56" x="50.0" y="120.0"/>
      <transitionPoints id="57">
        <Point2D.Double id="58" x="560.0" y="210.0"/>
      </transitionPoints>
      <id id="59" value="a9cc6673-d980-47e7-a1ca-ded80a75224c"/>
      <revision>1</revision>
      <bentStyle name="STRAIGHT"/>
      <startLabel>0..1</startLabel>
      <middleLabel>rents</middleLabel>
      <endLabel>0..*</endLabel>
    </AssociationEdge>
    <CompositionEdge id="60">
      <start class="ClassNode" reference="26"/>
      <end class="ClassNode" reference="33"/>
      <startLocation class="Point2D.Double" id="61" x="30.0" y="70.0"/>
      <endLocation class="Point2D.Double" id="62" x="80.0" y="40.0"/>
      <transitionPoints id="63"/>
      <id id="64" value="f7c05e18-e5eb-4aa2-9a7d-5ba709d18aa0"/>
      <revision>1</revision>
      <bentStyle name="AUTO"/>
      <startLabel>1</startLabel>
      <middleLabel></middleLabel>
      <endLabel>1</endLabel>
    </CompositionEdge>
    <AssociationEdge id="65">
      <start class="ClassNode" reference="33"/>
      <end class="ClassNode" reference="3"/>
      <startLocation class="Point2D.Double" id="66" x="70.0" y="80.0"/>
      <endLocation class="Point2D.Double" id="67" x="50.0" y="0.0"/>
      <transitionPoints id="68"/>
      <id id="69" value="d273d30d-bfcc-4bfa-97ff-8d4b996b3ae9"/>
      <revision>1</revision>
      <bentStyle name="AUTO"/>
      <startLabel>0..*</startLabel>
      <middleLabel></middleLabel>
      <endLabel>1</endLabel>
    </AssociationEdge>
    <AssociationEdge id="70">
      <start class="ClassNode" reference="33"/>
      <end class="ClassNode" reference="12"/>
      <startLocation class="Point2D.Double" id="71" x="10.0" y="60.0"/>
      <endLocation class="Point2D.Double" id="72" x="70.0" y="10.0"/>
      <transitionPoints id="73">
        <Point2D.Double id="74" x="530.0" y="210.0"/>
      </transitionPoints>
      <id id="75" value="eac726a3-3026-4c88-822f-9240f77a489a"/>
      <revision>1</revision>
      <bentStyle name="AUTO"/>
      <startLabel>0..*</startLabel>
      <middleLabel></middleLabel>
      <endLabel>1</endLabel>
    </AssociationEdge>
    <AssociationEdge id="76">
      <start class="ClassNode" reference="12"/>
      <end class="ClassNode" reference="12"/>
      <startLocation class="Point2D.Double" id="77" x="60.0" y="250.0"/>
      <endLocation class="Point2D.Double" reference="77"/>
      <transitionPoints id="78">
        <Point2D.Double id="79" x="380.0" y="520.0"/>
      </transitionPoints>
      <id id="80" value="a126449e-36de-4a7b-aaaf-8c5e210ffd38"/>
      <revision>1</revision>
      <bentStyle name="FREE"/>
      <startLabel>0..*</startLabel>
      <middleLabel>validates</middleLabel>
      <endLabel>1</endLabel>
    </AssociationEdge>
    <CompositionEdge id="81">
      <start class="ClassNode" reference="40"/>
      <end class="ClassNode" reference="3"/>
      <startLocation class="Point2D.Double" id="82" x="40.0" y="60.0"/>
      <endLocation class="Point2D.Double" id="83" x="70.0" y="100.0"/>
      <transitionPoints id="84"/>
      <id id="85" value="748d2524-dcf5-4d31-9f09-7919ead33844"/>
      <revision>1</revision>
      <bentStyle name="AUTO"/>
      <startLabel>0..*</startLabel>
      <middleLabel></middleLabel>
      <endLabel>1</endLabel>
    </CompositionEdge>
    <AssociationEdge id="86">
      <start class="ClassNode" reference="12"/>
      <end class="ClassNode" reference="3"/>
      <startLocation class="Point2D.Double" id="87" x="80.0" y="200.0"/>
      <endLocation class="Point2D.Double" id="88" x="30.0" y="170.0"/>
      <transitionPoints id="89"/>
      <id id="90" value="d6bd6c69-6dd1-4337-afa4-a1485d1cfc0c"/>
      <revision>1</revision>
      <bentStyle name="STRAIGHT"/>
      <startLabel>1</startLabel>
      <middleLabel>validates</middleLabel>
      <endLabel>0..*</endLabel>
    </AssociationEdge>
  </edges>
</ClassDiagramGraph>]]></SCRIPT>
	<BR />
	<BR />
	<IMG alt="embedded diagram image" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAA0MAAAKZCAIAAAD1cGdFAABZS0lEQVR42u2df0gcWZ7As9vT9DTS
9Lkr0rgyKzK5bOOJIzO4bTYEEcFILmQWCUjIH0MIMjKIEU8cBskte+IMSOIcIStCcMUNrgRyIq7x
JFwmZJeMJAPiekGcIJFcyA4iGUSGICJ93/ElL2VXdXXZsdvq9vP5Q56vXv3oV6/e+9SrV/UORAEA
IAM5ADuBAgNZWxWQBQAAGWpyZAJ5BUDhBgDATsgrAEwOAACwE/IKAJMDAADsZHfz6u+vIDcAkwMA
AEwOkwPA5AAAAJPD5AAwOQAATA4wOcDkAAAAk8PkADA5AADA5DA5AEwOAAAwOUwOAJMDAMDkMDkA
TA4AADA5TA4AkwMAAEwOkwPA5AAAMDnA5ACTAwAATA6TA8DkAAAga0zuwCs8Ho/f749EIrOzs/ES
37t3r6qqCpMDwOQAAMBFJqfCd+/elXB5ebmTxJgcACYHAAAuMjn1r9frlcDS0lJVVZXf75d/y8rK
pqamfD6f7sCTBJubm62trTlbSGBjYwOTA8DkAAAwuT0zuTt37kg4EolI+P333x8bG5PA4uKiRBYU
FMQk7uzslPC1a9euX78ugQsXLmByAJgcAAAmtzfj5BS1tbVLS0tq0f3799vb28vLy9UouhiTE7eT
8Pr6+ubmpgSKioowOQBMDgAAk9ubPrmpqSnRtUgk8sMPP8i/V65ckfgTJ0588803Oo3R5CSxUQGV
6mFyAJgcAAAmtwcmJ1y+fFnCbW1tElaj4ja3sDS5UCikEuxtXmFygMkBAAAm95LS0lKPx/Po0SP1
8HR2dra/v1+nCQQCEnjx4oWEOzo6JDwwMDA3NyeBo0ePYnIAmBwAACa3lyZ38eJF9VB1dHQ0Ly9P
1K21tVWnuXHjhs/nU9K2sbGh3l2VmLq6umfPnmFyAJgcAAAmRwWOyQFgcgAAmBwmB4DJAQAAJofJ
AWByAACAyWFyAJgcAAAmB5gcYHIAAIDJYXIAmBwAAGBymBwAJgcAgMkBJgcUb7IAAACTw+QAMDkA
AMDkMDkATA4AAIx8e6nyQONNTA6TA8DkAAAyjJuNW9OZYnKYHAAmBwCQeRZXeekmfXKYHAAmBwCQ
ofB0FZMDwOQAADA5TI7cAEwOIGvrenAOBcYNJgfOweQAkwPIfpMjE8irzDI5MsZ5icXkAJMDwE6A
vMLkMDkATA4AOyGvAJPD5AAwOQDshHaREguUWMDkAIB2kXaREkuJBcDkAGgXaReBEkuJBcDkAGgX
aReBEkuJBcDkAGgXaRcpsZRYSixgcgC0i0C7SImlxAJgcgC0i7SLe/4TmGmDEguAyQFgcrSLnG5+
AiUWAJMDoF2kXeR0U2IpsQCYHADtIu0iJgeYHGByAJgcYHL8BEosACYHQLtIu8jpTu9P2NzcTMMx
pGcvlFgATA5gz5p2/Zqhx+Px+/2RSGR2dnanq9MuYnI7/QllZWUZtBdKLAAmB+Bqk1Phu3fvSri8
vDwL8gqTc/lPSM8PzJRsxOQAkwPA5HbB5NS/Xq83uvVYqrW1NWcLCfzP//yPLKqrq9Mpjx8/bvxs
WEz6jY0NiQwEAhKWwMWLFyXZtWvXJNzW1ibxtIv7x+QmJiakUHk8ntLS0jt37kQNPcESnp6elpsH
SZCfnz80NKTX7enpKS4utlzduHFjQFYpKiqSxJOTkzF7weQAMDmA7Dc5aSYlHIlEJNzZ2anc6/r1
6xK4cOFCWVmZBBYXF2Xpo0ePJKxi1Orm9BJ55MiRiooKCYgCSmRDQ4OEZfsST7u4f0xO1Eop2tTU
lJIz49JwOHz79m0J3LhxIxgM6qXDw8NqlJvl6ua9SKCjo0NWEY1TdyNR+uQAMDmAfWJymtra2qWl
JYkvKCiQf9fX16VplEBRUdHAwIAE2traolv9ahLu7+/XJmdOL5Gibh6P58WLF9KyvvPOOzk5OZJA
YpTS0S7uE5M7fvz46dOnxcNUT63NDzRqmX5ZwXJ1y1V0AnOPHSYHgMkBZLPJqQ4PcaxIJPLDDz/I
vxI2Gp78Ky1rKBQSG1tZWZG/eXl5omV6dXN6iWxtbZVwS0uL/O3u7pa/Kqa5uZl2cf+YnBSYmpoa
sflAIDAzM2Ne2tXVJXIfDoctDcxydUuTs4/E5AAwOYBsNjnh8uXLutdNpM3YL6L43e9+J5HV1dX6
+ale3TL90NCQRIrz+Xy+jY0Nv98vYYnRw6FoF/eDySmkbAwMDBQUFMQsraioEMsfHx9fWlqyMbCY
1TE5AEwOgKY91uSE0tJSj8fz6NGjjo4OiZe2c25uTgJHjx6VpcvLy16vV70V8d133xlXt0wvzbNK
cOLECfn3t7/9rfp3YmKCdnH/mFw4HFZn3DiCTQJra2sSEL9fWFhYX19Xfbfmn2+5ukOT03vB5AAw
OYB9YXLqJVMRr42NDfUuqs/nq6ure/bsmUrQ1NQkCc6cOROzumV69WKE8MUXX8i///mf/6n+lZab
dnH/mNz09HRJSYncIYhXaYmvr6+XoiKBsbExcbVgMKi6hM0/33J1y3dXzbvWe8HkADA5AJr2TMor
TI6fQIkFwOQAaBdpFzndlFhKLAAmB0C7SLuIyQEmB5gcACYHmBw/gRILgMkB0C7SLnK6+QmUWABM
DoB2kXaR002JxeQAMDkA2kXaRUyOEguAyQFgcrSLmBw/gRILgMkB0C7SLnK6KbGUWABMDoB2kXYR
kwNMDjA5AEwO0tIufnup8kDjTU43JRaTA8DkAGgXM6xdvNm4NUMsJkeJxeQAMDkA2sWMahe3LK7y
0k365CixmBwAJgdAu5ih7SJPVymxmBwAJgdAu4jJYXKAyQEmB0BdDzsAk6PE7rsSC4DJAdDDQQ8H
JsdPyNQSC4DJAdAu0i5icvwETA4AkwOgXcTkMDlKLCYHgMkB0C7uXru4sbHB6eYnYHIAmBwA7WLm
tYvNzc0SX1tb+/3333O6+QmYHAAmB0C7mBnt4sTExM9//nP9kuBbb70lVufy/jlMDpMDwOQAMLn9
3i7evXv36NGjP/nJT8wffQgEAgMDA5xufgImB4DJAdAuui6vZmZmzp496/F47D/i9c4779y5c4fT
zU/A5AAwOQDaRRflVW5ursMvsv70pz89fPjw06dPOd38BEwOAJMDoF3cYx4/fpwdH/2nxGJyAJgc
ACa3T/OqqqrqF7/4RU5Ojr0t/frXvz548OCZM2cePXpEvlFiMTkATA6AdtEt7eKXX34pMldeXv7W
W2+ZHe7dd9+tqKioqamZmZkhxyixmBwAJgdAu+i6dnF6evr8+fO//OUvw+Gwdrif/exnv/nNb8rK
ysbHxzPoW8GUWEwOAJMDoF3cj+3igwcPPvjgg8rKysLCwkgkUlxc3NfXh8NRYjE5AEwOgHYxM9pF
8bbe3l6J//TTTzNijgdKLCYHgMkB0C7SLmbqvKuUWEosACYHQLtIu0i7SImlxAJgcgC0i7SLQIml
xAJgcgBpaBc3NzdTcQAp2iztIiUWKLGAyQHQLr6mrKzM4QY1fr//6NGjCwsLb75Z2kUwFzBICCUW
MDkATG5nKY3J1tfXu7q6IpFIdnSx0C66jb+DYygtgMkBZLnJSaCnp6e4uFjC09PT5eXlXq83Pz9/
aGjI2BEi4efPn9fV1cnS2tpaCZu3Y9z+5uampFThJDaLyQEmh8kBYHIAjkxueHhYjVoLh8O3b9+W
wI0bN4LBYEzKpqamp0+fSmBsbKylpSXeBhUDAwOHDx9W4TfZLCYHmBwmB4DJAdiZnOXLB+bOtry8
PL00FAqZ02u8Xu9vf/tb5WdvuFlMDgAAMDmAxEYlrKysdHV1NTQ0qHlFzSk1Ho8n3gYnJiZKS0vX
1tZ2ZbOYHAAAYHIAjkyuoqKiu7t7fHx8aWnJnEA/GLXfYHTr0ap4265sFpMDAABMDsCRyfn9/oWF
hfX19ZaWFh3v9XpVB1tTU9OTJ08kMDIyYn4vNWacXE1NzdjY2JtvFpMDAABMDsCRyYl7hcPhYDB4
+fJlHV9fX+/z+aJbD0lra2vFwEpLS+fn5222I4icSTKxt+Q2i8kBAAAmB5DY5ACTAwDA5AAwOUwO
AAAwOQBMDpMDAABMDgCTw+QAADA5AEwOk8PkAAAwOQBMDpMDAABMDmC3TM5yqq54OEy8o21mmsnd
bFTzUVRe+tZupW8vVTbepJwBAGByACk1ubKyMudrOUxsmSxzewG1yc3O/uVS5QElaN/qkJXEHahs
/JG4SQAAAJMD2A2T25FgOUycZY9uDSb3h0btZjYq98rm7HvtAAAAkwN4I5PTU9dL+Pnz53V1dV6v
t7a2VsISI4F79+5J4NatW6dOnTIm1q42MTEhq3g8ntLS0jt37sRsU/729PQUFxfHuKNEFhUVyYqT
k5MqcmVlpaqqKi8v78qVK24Twdcm95f2ytd6drMxrqvd3BK+m410yQEAYHIAqTM5Y6Cpqenp06fR
rcm1WlpaJDA7OxuJRDY3N99//321yOxYYmNDQ0MSmJqaUsYWs/Hh4WE1bM4Y2dHRIZGicbK6imxu
bu7t7ZVICbjX5P5Qf8CRyQEAACYHkF6Ty8vL00tDoZAKnDlz5sSJE7/73e9iEmuOHz9++vRp0biN
jQ3Ljeu3H4yROrGOlD2qSVqfP3+e+X1yAACAyQGk1+QOGPB4PCry/v37Xq/3xYsX8UxuZWWlpqZG
0gQCgZmZmXgbTxipO+ei7html8w4OQAAwOQA0mlywWDQnKylpeXw4cNffPGFvWNtbm4ODAwUFBQk
bXL5+fmqT25tbc3FJvcX/SIDIgcAgMkB7L3Jeb1ekafo1ji5J0+eSGBkZCQSiUhgYWHh/fffF8Eq
LS1V4+R0Yk04HJ6YmJCAcdCbTubc5EQZe3t7JdDa2qp7BN1mctbfk9NOh9wBAGByAGk2ufr6ep/P
F916TlpbWysSJt42Pz8vMSdOnPjb3/4W3Xqb4eTJk8bEevXp6emSkhJxL1lRKZ1lsoQm9/z58+rq
6mAwePnyZb/f72KTAwAATA7ANSbnNkZGRqqqqjA5AADA5AAyxuSampoCgYDP5zty5Ih6yIvJAQAA
JgeQGSbn8rzC5AAAMDkATA6TAwAATA4Ak8PkAAAwOQBMDpzkVRbAeQQATA4Ak4uLnpUrpaRnL+a8
yvQ+OUwOADA5AEzOjrKysl3Ztf1S53vB5DA5AMDkADC53d/gm5jcnhgJJgcAgMkBuLRpX1xcLCkp
CQaDo6OjelFPT09xcXF0a+qFuro6r9dbW1srYZVgenq6vLxcIvPz84eGhqKGkWTxVlleXq6urvb7
/deuXTNP9mC5NIm9YHKYHABgcgD7y+ROnTp15cqV2dlZpW5q0fDwsBqR1tTUpGZcHRsba2lpUQnC
4fDt27clcOPGDVHAmA1ariKRapsSY7YKy6VJ7AWTw+QAAJMD2F8mFwgENjY2YhbpFwvy8vJ0fCgU
stmODliukp+fr7a5urpqtgr7pc73gslhcgCAyQHsL5Mzt/ExM9xrPB6PilxZWenq6mpoaAiHw+bt
WK7i9XptrMJyaRJ7weQwOQDA5AD2l8lZ9snpsH6saaSioqK7u3t8fHxpacnsWJarhEIhtZe1tTWz
VVguTWIvmBwmBwCYHMD+Mrn6+vrBwcGHDx8ax8npZE1NTWo++5GRkUgkoiL9fv/CwsL6+rpxWJvX
6xUPi7eKpOzv75dAe3u72SoslyaxF0wOkwMATA5gf5nc4uLioUOH8vLyJicnza3+yspKbW2t+FNp
aen8/LyKHBsbC4fDwWDw8uXLRiP0+XzxVlGvmoZCIbFGcweb5dIk9oLJYXIAgMkB7C+TA0wOAACT
A6Bpx+Q43QAAmBwATTsmx+kGAMDkAGjaMTlONwBgcgCYHCaHyQEAYHIANO2YHKcbAACTA6Bpx+Q4
3QCAyQFgcoDJAQBgcgA07ZgcpxsAAJMDoGnH5DjdAACYHABNOybH6QYATA4Ak8PkMDkAAEwOgKYd
k+N0AwBgcgA07ZgcpxsAMDkATA4wOQAATA6Aph2T43QDAGByADTtmBynGwAAkwOgacfkON0AgMkB
YHKYHCYHAIDJAbilaQfnYHIAAJgcAE17puYVJgcAgMkB0LRjcpxuAABMDoCmHZPjdAMAJgeAyQEm
BwCAyQHQtGNynG4AAEwOgKYdk+N0AwBgcgA07ZgcpxsAMDkATA6Tw+QAADA5AJp2TI7TDQCAyQHQ
tGNynG4AwOQAMDnA5AAAMDkAmnZMjtMNAIDJAdC0Y3KcbgAATA6Aph2T43QDACYHgMlhcpgcAAAm
B0DTjslxugEAMDkAmnZMjtMNAJgcACYHmBwAACYHQNOOyXG6AQAwOYB0NO3gHEwOAACTA3Apf3cN
RmdyJ5gcAAAmB4DJYXKYHAAAJgeAyWFymBwAYHIAgHCQsQAAmBwAIBxkLAAAJgeAcAAZCwCAyQFk
pnDcbFSfAKm89K3dSt9eqmy8Sd5hcgCAyQGAa4RD/OyAErTXISuJO1DZ+CNxkwAmBwCYHACkWzhu
Nmo3s1G5VzZn32sHmBwAYHIAkEbhED97rWdidfFcTQmfQfsAkwMATA4A9lg4tsmbjckBJgcAmBwA
uE04nPbJASYHAJgcALhOOByPkwNMDgAwOQBwmXC8fpEBkcPkAAAwOYCMEw7T9+S00yF3mBwAYHIA
gHCQsQAAmBwAIBxkLAAAJgeAcAAZCwCAyQEgHEDGAgAmBwAIBxkLAIDJAQDCQcYCAGByAAgHkLEA
gMkBAMJBxgIAYHIAgHCQsQAAmBwAwgFkLAAAJgeAcAAZCwCYHAAgHGQsAAAmBwAIBxkLAIDJASAc
QMYCACYHAAgHGQsAgMkBAMJBxgIAYHIACAeQsQAAmBwAwgFkLABgcgCAcJCxAACYHAAgHGQsAAAm
B4BwABkLAJgcACAcZCwAACYHAAgHGQsAgMkBIBxAxgIAYHIACAeQsQCAyQEAwkHGAgBgcgCAcJCx
AACYHADCAWQsAGByAIBwkLEAAJgcACAcZCwAACYHgHAAGQsAgMkBIBxAxgIAJgcACAcZCwCAyQEA
wkHGAgBgcgAIB5CxAIDJAQDCQcYCAGByAIBwkLEAAJgcAMIBZCwAACYHgHCQsWQsAGByAIBwkLEA
AJgcACAcZCwAACYHgHAAGQsAmBwAIBxkLAAAJgcACAcZCwCQqtoMdgAlBhAOMpbqm5ofwF1VAblA
mwqUOjKWnwDkM2ByXM8AlDoylp9AUQHA5LieASh1ZCxlg3wGwOR2N7P+/gpyA2hFyFh+AjU/ACbH
9QxAa03GUjao+QEwOa5nQDgAkwNqfsDkgOsZaK3JWH4CUPMDJsf1DEBrTcbyE6j5ATA5rmdAOICM
pWxQ8wNgclzPQGsNmBxQ8wMmx/UMQGtNxvITqPkBMDmuZwBaazKWskHND4DJcT0DwgGYHFDzAyYH
XM9Aa03G8hOAmh8wOa5nAFprMpafQM0PkB0md+DAtt3F/Mv1DEBrTcbuyU848AqPx+P3++vr65eX
l1N9/Pfu3auqqqLmB8DkuJ4B4QBMbtcq556eHgmfOnUqzS0CNT9ABpvc/fv3Dx8+7PV65V5QbtGe
PHkikZubm62trTlbSGBjY0OvUltb+/7773M9A8IBmNyuV85S2UpYamPLKretrS0QCEi13NHRYVz3
+vXrwWAwEol89913Tipwn8+nOwLLysrk76NHjyTN4uKiisHkADLJ5IqKiiTw/PnzmZkZCVRUVEhk
Z2enhK9duyYVhAQuXLigVxkfH19ZWeF6BoQDMLk0mJyucn//+9/Lv319fVevXpVAV1eXTtPc3Dw0
NCSBs2fPOqzA9U4/++wzCfT29kpY/ur0mBxAxpic3OGpmzCpHV68eKGWFhQUSOT6+rrc20lAbE+v
om7vuJ4B4QBMbncrZ6lvxc8kfObMGXOVW1hYqKplQQJSS+s0UnWrSKnPHVbgeqd37tyRgBozV11d
LeG5uTlMDsCNJuf1emNMTmIkMDIyEgwG1VWdl5cn93AS6fF4DhiQf6N7Pa6C6xkQDjI2i01O1bSi
YqJxz58/N1e5xjpcV+DGNDrSSQVu/Fd2KmmePn0qf4uLi92Wz9T8gMm9JDc3V3Ynt2jqzk/fvUW3
+vPHxsY++ugjHRkKhXRiyyuf6xkQDsDkdtHkEsbrnjbV/WbsaVtdXVWRcjfusAI3/tvQ0CDhkydP
yt+2tjZMDsClJtfc3Cy7u3jxooQHBwcl3NjYKOFIJCLhb7755tmzZxI4dOiQRHZ0dEh4YGBgbm5O
AkePHsXkAOEAMnYPTe7ChQvyb39/vxon193drdO0tLSMjIxIoKmpyWEFrsbVqBE1w8PDugNvenoa
kwNwqcnJFStXe25ururA/+STT9bW1iReBK6+vt7v93u93iNHjjx8+DC61UunXn3y+Xx1dXWSBpMD
hAPI2D00OamW29vb1RupnZ2dxjSXL1+WOry6ulq9zeCkAr9x44YsVZL3/Plz9UD24MGDLsxnan7A
5LIns3ZwPX97qfJA401yDTA5MtYhO6w0XPIT3vwGe3Nzc3V1tbi4WLbzt7/9DZMDwORccD3fbNyq
3DA5wOTIWGfsvNJwyU/wbfEmWwgGg7KFQ4cOXbt2LePv4QEwuSwwua0KufLSTfrkAJMjY51b3I4r
DcoGJgeAyaXyeubpKmByZOyO+BaTw+QAMDlMDhAOwOQAkwNMDjA5QDjIWEwOMDnA5DA5AEyOjMXk
MDkATA6TA4QDMDnKBiYHgMlhcoBwkLGYHGBygMlxPQNgcmQsP4GaHwCTy9jr+dixY2oaaQBaazJ2
15HqJRQKff/995QNTA4Ak9vl63lyclJNU/PVV1+ROYDJkbGpYH5+XtUzH374oZpsnrKByQFgcm96
PT948ODtt9+Wfz/66COyBRAOMjbV6PvGzz//nLKByQFgcm90Pbe0tKgq9fHjx+QJIBxkbNoQjVOV
j4gdZQOTA8DkksqsLTo7O8kNQDjI2D3h2LFjui7iPGJyAAcAwOVQT1H3wd6CyQF9ctlW9X/55Zfk
BgDsCefPn8fy6ZMDwOSSv55Pnjyp6lDL7wIAAKSIP/7xj6rykUCUJ++YHAAml/T1fPv2bVWffvrp
p2QLAKSar7/+WtU5H3/8sf4WCbU3JgeAyb3R9dzX16fq1vn5eTIHAFLB999/r+qZ9957j+/JYXIA
mNwuX89SsRZtQeYAQCqQ6iXeN4+ovTE5AEyO6xkAMrhGIhOo+QEwOa5nAMDkgJofMDmuZwAATI6a
HwCT43oGAMDkqPkBMDmuZwDA5ICaHzA54HoGAEyOmh8Ak+N6BgDA5Kj5ATA5rmcAwOSAmh8ootQF
XM8AgMkBNT/sQ5Pb3Nx0zy9Jw8FwPQMAJofJAbjU5CYmJnw+3yeffOK8digrK9NbGRwc3NsqRh9M
6g6D6xkAMDlMDsClJuf1eicnJ5OrRyRw+PDh5eXlPaxi0rBHrmcAwOQwOQA3mtyBV8T4WU9PT3Fx
cXSrx05Uz+PxlJaW3rlzx7zK9PR0Q0ODuYqR+PLyclk3Pz9/aGhIL+3r6wsGg7m5uaOjo7du3Sos
LDSq5PPnz+vq6iSmtrZWwjHbTHgw+rBjfktRUZFxLysrK1VVVXl5eVeuXHFSJ3I9AwAmh8kBuNHk
YqRHB4aHh9X4MxEg5WFTU1NKksyrNDc3j4+PxywKh8O3b9+WwI0bN0Td9FJJvLGxIQ4XiUS6u7tl
LyJYsheVoKmp6enTpxIYGxtraWmJOeiEB6MP2xjZ0dERsxc5ht7eXomUACYHABlqcqkeJeyqIdGY
HMDOTE5fwMePHz99+rSYk+iXuR5RgbW1tYqKCvkb72bRmF4lU2G9TZ0gLy9PrxUKhWK2k/Bg9GEb
I817kS2vr69Ht7oAMTkAyFCTsxwlvIukYRQyJgcHYCfswOR0upWVlZqaGq/XGwgEZmZm4qUcHx9v
bm42xsiKXV1dDQ0N4XDYcsuWYePhejyemPPt8GASRurOOYe1EtczALjQ5FItVfv8MS41f5rLM+w0
r5yanGJzc3NgYKCgoMAmpUjb9PS0jqmoqOju7hbDW1pacm5y+jmsDU4Oxj4yPz9f9cmtra1hcgCQ
ibW5vuktKSlRg1Lkr+pFk0ipe3NycqqqqvQbae4chYzJASaXcpMLh8NyhUvAOM5MAuZnqVJfHD58
WMf4/f6FhQURppaWFucm19TU9OTJEwmMjIxEIpGY3+D8YOz3KIfU29srgdbWVnPPH9czAGREba4C
Fy5c6Ovrk0B/f39HR4eKP3funNz0Dg4OSqWqa1cXjkLG5ACTS7nJTU9Pyw2f6I5cqMqihPr6ep/P
Z97owMCAjpHKQsQrGAxevnzZucnJ/ZzcL8q+5L5wfn4+Zqnzg7Hfo9yPVldXq2MT4+R6BoDMNbn7
9+8fP35cVYa3bt1S8c+ePZOA3EvrBx3uHIWMyQEml3SZZLauHxkZGamqquJ6BoDMNTmhsLBQSVtM
t1nUMCzYnaOQMTnARjC5ZGhqapLayufzHTlyRD3M5XoGgMw1ucbGxpaWFv1pT4lfXV2NbvXJ5efn
q0h3jkLG5ACTw+S4ngFgn7Z8epTw5ORkbm7u1atXdYK2tjYJDA4Otra26jtYF45CpuYHbAST43oG
gH3a8ulRwhsbG3psnErQ398vi06ePKk656JuHYVMzQ/YCCbH9QwA+73lu3fvXkVFhauaRoejkKn5
ARvB5LieAWC/t3w5OTl6ykRBdaTtCTsdhUzND9jI3picqybjS8PBcD0DAC0f9/BAeXapySWRiXoy
Pll3cHBwb09JGmYG5HoGAFo+TA4oz9ljcsZ1Dx8+rGeD2ZNTkoY9cj0DAC0fJgeUZ7eb3PT0dHl5
udfrzc/PV9O2RB1Mxidr6Y8YJdyaLO3r6wsGg7m5uaOjo7du3SosLDTO2efOmQG5ngGAlg+TA8qz
200uHA7fvn1bAjdu3NDfkEw4GV90a6I9PdjWfmuyVBJvbGyIw0Uike7u7pg5+9w5M+D2vLvZqOSx
8tK3Cdf89lLlgcablD6gbOxTHFYXUhp2UBjc0PKlboCye8ZhY3KYXOaZnGXOJpyML7r1Le+Kigrz
ByQt06tk0Thz9rlzZkCdd7Ozf9HNb+KG+GUdTmsNmNx+P8c2Z/vHRZWNP+K4QNhXs+lpX42jpXd3
v2kY+ozJZaXJ3bt3T3/4xhje0ZGktKQld1Q7M7mVlZWurq6GhoZwOGyMdDIZ3/j4eHNzc8KtWX5J
MmaDLpwZ0GByf2jUla1tS7xlcZWXbtJa74/2uvLHZviVtb/qhjEWlcpLl7bF3rT+j9KSVdx0WF0o
m3PQyZ9Wk9urfhT39NBgcplVlowelpyTpdrk3nz7iU2uoqKiu7tbnGxpaSlmZ04m4xNpm56ett9a
QpNz58yAr03uL+2Vr+tbqaYTVb70u+yXnpfXp1kXi+0dMq/KisXi1+095SXrFN9JdaEKgEH7HLd8
y8vL1dXVfr//2rVrxlkWzKONzYOMhcXFxZKSEql1R0dH9ZYtRxtLTZ6Tk1NVVaXeb4sZoKwPRt1p
yyHJXbdxgzEjlfd86DMml+kmJ14hZ1xKvhSDsrKyqakpn8+nC48xbJlYiURbW5sUfkksS9W3D9Uq
UhQPHz5cWFioho2pyKGhoUgkEggEurq6pJjl5uaKhKgEsqnW1tacLSSgHgOqteTKkk2FQqEbN27E
HFWqTE5+58LCgihOS0uLcbibw8n45DKWI7bfWkKTc+fMgK9N7g/1BzA5sDvLxlLxqm02JtDhbSa3
g/4YyKQuuR1VFztv+aTCVIODjdWs5Whjy0HGp06dkjZpdnbWOOzYcrTxuXPnJHJwcFA2Hq+ObWxs
VB+lkh1Jer3UPFJZs1dDnzG5TDe5999/X4q3uhuR1VXPTrw+OcvEUookLLdA8/PzElBTpLx8MtLY
qCIPHjyoIyW9Wl1Naix6IwGxPUnQ2dmpNnX9+nUJXLhwQa/12WefzczM6JTp6JOTnyqqpObLS2Iy
PmFgYMB+awlNzp0zA9InBzsxOSNbJSSByb3stHP8Hg1kWZ9c8i1ffn6+Ep3V1VX70caWg4wDgYDx
32j80cZqRle5Mze+vhYTyM3NVevGJDOPVNbs1dBnTC7TTU64f/9+e3t7eXm5Hotl83TVnFh8zljA
jGvpmwd1q6AiX7x4ocO688i4KSmBsqIEioqKdMoffvjBvKmUmNx+xuHMgEmMk8Pk9rHJmc54QpOz
7sWBLOiU20l1sfOWz3LIr+VoY/tBxvY32MZIvUfzUvtklrvbq6HPmFymm5x6jH7ixIlvvvnG+Dje
0uQSJo4xuZhwvM3qsFxl5osu4aYwuTdlpzMDxry7GjvMCZPD5Axn+bWMWQyJszK5mOexmFx2lYwd
VBc7b/lCoZDqoDIO+bUZbRwzyNiyT85SnlZXV1VnW35+fjy1kv2qzgzZpmzZiclZHlUahj5jcplu
cmrM2eYWCZXLMrHuSHtzk5PLMF73HibnrnJm9z05m14WTG7/mZzhAeurImJpci8fqf4YNjyRpbRk
X7ec4+pi5y1fS0tLf3+/BNrb2+1HG1sOMq6vrx8cHHz48KF5jFqMPLW1tUlAEre2tupusJgBymfP
nlUDwGPGydk02Hs19BmTy3STUx42Ozsr5V/rkdw/6MegxrBlYjVOTor03NxczDi5nZqc2pTcjahN
HT16NF5K41FhcntrcgAArmj51GuqoVBIGiT70caWg4wXFxcPHTqUl5dnfqs0Rp6kCfT5fCdPnlSd
c1GrAcrqRVrZfk1NjfHdVRsb26uhz9T8mW5yo6OjUm5FjMTdtSep90OVSBnDlok3NjbkXyktkkyu
F+O7qzs1ObWpnJwc2ZRcj2pQqWVK41FhcpgcAGQ5RUVFomjff//9rrR8aW5o9wqHQ5+p+TPd5LAR
TI7rGQDcjvoOgvDhhx/GPI5Jc+2tesjczE6HPlPzY3KYnEtJ3Wx9XM8AsCdMTk4qn/v8889p+biH
x+TIqyw3udTN1sf1DAB7iGic8jk1oI2WD5PD5CiT2WlyKZ0HkOsZAPaWY8eOvflsP0DNj8lloclZ
vgpkOUmf5XR+MVPjmWfEm56eLi8vl5j8/Hw1MYtK2dfXFwwGc3NzR0dHb926VVhYaFwr3r7iHV5K
Z+s7AADgJr766itaNUwOk8PkEnwy2zwdnuV0fjFT45lnxAuHw7dv345uvX9rnMKlubl5Y2NDHC4S
iXR3d8esZbkvTZpn6+N6BoA95/z58+7sk0vdGGVMDpOD5E3Ocjo8y+n8YqbGs5liL8ar1Lcf461l
uS9Nmmfr43oGgD3kj3/8oxI4CSRs+ZJrFycmJnw+3yeffJLE6pZjlDE5wOT22OTiTYdnns4v3ie8
jZvq6upqaGgIh8P2O40mmjpQk+bZ+rieAWBP+Prrr1U1+PHHH+tvkaSi5dPDTpLYeLa2xNT8mFzm
mdz6+npMhsZMh2c5nV9CJ6uoqOju7h4fH19aWnJucjZTB8Y7vNTN1sf1DABp5vvvv1cO995778X7
npzlgGbjh+mNT2NtBh/HjDNWi5aXl9UNc3V1tZ6zwTzuOYtfwqDmx+QyxuTUrZhYkZrIQkVaTodn
OZ1fQifz+/0LCwsiTC0tLc5NznJfmjTP1sf1DABppqioSGqex48f27R89iOGFT09PXIvHU00+Nhc
VTY2Ng4ODka3z6Mab9zzfmg1k4TZtzG5NJickqFAIHD16lX76fAsp/NL6GRSa8jFr2bEc25y9vtK
82x9mBwAuLDlsx8xLMzMzEgaFbYffGyuKnNzc9WAY7kPt38gg8nF5WbjVn8lJofJpdjkIJpotj5M
DgBc2PLZjxj+4YcfjA9G7Qcfm7XM2EboRx8Jxz1jctstrvLSTfrkMDlMLpU4nK0PkwMA17Z88UYM
nzt3bnp6WiezH3xs1jJJr/rkNjY2pJ5UkQnHPWNysfB0FZPD5LLnegYA2NWWz3LEsFp6/fr1zs7O
mBtXm8HHZi07e/asGFt0+zg5y3HPeowyNT8mh8lhcpgcAIDTls9yxLBaevDgwZh3V+0HH5sDy8vL
1dXVkr6mpkY/orUc96zHKFPzY3LJ5TM4B5PD5ACAPgzA5CjP2VAmMTlMDgBo+QCTozxjci4g1bP+
YXIAQMuHyWFylGdMLlUn2HLWv138gZgcANDyYXIK49f7gPKMye3OCU71b8HkAICWD5MTmpubJb62
tvb7778niyjPbjE5CYyPj+fk5FRVVS0vL6tI8+R60Thz/JkjDx06pOaEmZubk42rDxpJzMGDB6Nx
5vKTZD09PWq2GfXClN/vv3btmvl1KvPuYmYM1NsxriuRRUVFeoro6NZrXPJ78/Lyrly5krAYYXIA
QMu3z1tNaX1+/vOf6xbnrbfeEqujf47y7BaTO3fu3Obm5uDgYFNTk4q0nFzPco4/c2Rra6uare/y
5csFBQVqyr/+/n4p9NE4c/nJMQwPD6vhbnIMKmz8XpHGfp5B43aMkR0dHRJp/OSSHExvb69Eqhss
TA4AsqzlMw8gTvWQ4jfEbYena/67d+8ePXr0Jz/5ifmTEIFAYGBggDKJye29yT179izqYHI9yzn+
zJESbmhoiG59ZKizs7OmpkaF1UcmLefyk13oazg/P1+FV1dXzSfYfp5B43aMkTqxjgyFQnIA0a2p
VzE5AMjEls++7tIDiHUyyyHFu9u4TkxM+Hy+Tz75JIktOD+8tOXzzMzM2bNnPR6P/Se+3nnnHf2c
CjC5vTE5nch+cj3LOf7MkeJSYmPKyUSh/H6/muxF6ZTl7iwjLU+w/TyDxvT2kfZ7weQAINNNzrzU
eZOZdOOqB7EksQW3tehyPLm5uQ6/1/rTn/708OHDamQRYHJ7YHKrq6vRrU4yZWDROJPrKWLm+LOM
PHnyZH9/v+qZq62t7ejoOH78uFpkOZefcRehUEg539raWrwTHG+eQecmJ79U9cnZ7AWTA4CMMDnz
yOaYAcSWMTEbsRyj/Pz587q6Otmy1OQStm+DLXdhOTba/oDdwOPHjzN0DgBMbp+aXFtbmwQGBwdb
W1tVpOXkepZz/FlGisYVFxfLXwl/8cUXoly9vb1qkeVcfsYTKXtUK7a3t5tPsOXu9Kx/zk1O9qIO
SX6yx+PB5AAgc03OcmSzzUxclrWi5RhliVT9TGNjYxKfxLFZjo22P2D35HNVVdUvfvGLnJwce3n6
9a9/ffDgwTNnzjx69AgrwuT2xuTEnHw+38mTJ1XnXDTO5HqWc/xZRj558kTWUrM1SwIJP3z40Hjb
FzOXn/FEqlvAUCgkF7/lrad5d3rWP+cmJ3uRw1A/ULQVkwOAzDU5+6UOTc5yjHJeXp5OKdVyEsdm
OTba+c/Z81bzyy+/FJkrLy9/6623zA737rvvVlRUSHOmR/tgRZjc3pjcfs6XkZERuevC5AAgc03O
cmTzTk3OcvSw0VoSPr5IuC/7odjuNDlhenr6/Pnzv/zlL9XRKn72s5/95je/KSsrGx8fd8+3SDC5
fWpyqjdrv9HU1BQIBOS3HzlyRPUdYnIAkKEmZzmy2UlgfX3d+Ea/eYyyZS/ajo7Ncmy0/QG7s9V8
8ODBBx98UFlZWVhYGIlEiouL+/r63PY9OUxun5oc7DTvkoTZ9wDgNTcbVd9O5aVvE1QcsfWGWX0s
RzabBxDrGPWGqQhWa2urcfSweYyy3PSqe92RkRHRlyRMznJstP0Bu7bmF2/r7e2V+E8//dSdczzs
Xcu+C+UZMDl3m9zLQo7JAcC2GzubW7wfF1U2/sj2JGZbshzZbB5ArGPUG2OBQODq1asxr6nGjFFe
WVmpra2VxKWlpfPz8wm9wXxslmOj7Q/Y5TW/m+d12KOWfXfKM2By7jW5LYurvHSTPrls71wxV2Vb
VdfLW1RJVXlpQWIqL13avsK2bVBI9kuZeXWi7XvrjUWIli/j7uH3i8lRnjG5fXI983Q1e9vklzXT
q9CWrX378pwb/O7HyK2omPTGepBisi/QRWR7OYjTQBqaSVo+TM6FJkd5xuQwOchwkdOnNVblbjZu
9b/9uPxVlLEYvA7b1H2Q3fqfzNmn9sbk3FU2dqk8p2imYJdPN5w+k3P4+aLdKkwuf4MJk4M4p1Xf
mRpuPV8meCV81ib3qvvOwYBhyJJig8lhclljcrtUnm1mCn6T32U5n2+GXkS7Y3IOl2JymNx+6l0x
9cmp2EvqJa1XI+PM44EtiwTdc/ut2Oy8ZsDkMDmXlY3dKc9OXqDJAqPYfZM7dOiQesP86dOnpaWl
Uavp8KLxX0eKmaHPGHj06JGIsKSRlHoV8+x7lpH2U/7FO8Kenp6ioiI9fzMmB2mrw0zj3vR7LrGj
5axNLmZFTC77eT3wO4mKAZPD5FxWNnahPDucKdjSCvTSiYkJWeTxeMRn7ty5Y96IeEJxcXGMrpjl
QWykqqoqLy/vypUrrrrcrE2utbVVfUBoYGDgs88+izqev89yhj7jziSBLL13715jY6OKtJx9zzLS
fsq/eEfY0dEhezTOx4rJQbpczvTaacxbq3GfqL4Mv351lUKy34qNFnddHhLVFalrWtw5omivjgqT
S3N5dhKwnwhYWn/VvzM1NaWMLWYjyltiIs3y0Nzc3NvbK5ESyACTu3XrVkNDgwTk7/T0tPP8tZyh
z7ii7mDLzc3VAfPse5aRzqf8Mx6Y/sbPrud7Jn5VCACyuK9od+s687CkXTeGiYkJn8/3ySefJHHM
zo8Kk8voOR6cBOyt4Pjx46dPnxaNM7bOxo3ouwJ7eZAti5NEt7oAM8Dk5FepfDl48KBK53D+PssZ
+ixjdMokIi2n/Es4YV96TO5Pf/qT6pV98eIFTQsAZK7JJVF57nTX+tFVEse8V00pJudCk7OfCFj0
QI3XCgQCMzMzNtdLEnMQu9fkolu9cRcvXjx79qz61+H8fZYz9Bl3Njc3ZzTFaJzZ9ywj7af8Szhh
X6pN7tGjR1JWPvzwwwcPHpw/f/7dd9/985//TP8cAOxVyxdvwLHDAUA2w5KiiYZH249biml9Ex6z
eRi0cV1MDpNzMhGwSMXAwEBBQUHSJifFT/XJWRqOG01OzdYyOjqq/rWcDs8csJyhz7gzuTglcPfu
Xf0k23L2PctI+yn/7I8w1Sb3H//xH6JuOruU2InVyeH99a9/pY0BgPS3fPEGHDscAGQTiCYaHm0/
bmmnx2w/UBuTy26Ts5kp2OFEwFJ+JiYmoq/mo4u3kYRFXUqyXCbRrXcJzD1/bjS57777Tn6n7lKy
nA7PHLCcoS/m3dWSkhJJs7q6aryfi5l9zzLSfso/+yNMkcnNzc3913/9l/yi8+fPW06cLBr3wQcf
iNLJD6elAYB0mly8AccOBwA5NDnL4dEJRzPv6JjtV8HkstvkbGYKtrcCvXR6elqaaXEvSaCUznIj
CYu6XB1iJkoz/H5/BpgcJOTIkSMfffSR6P+DBw/sU/7pT396991349keAEAqTC7hKGT7AUAOTS7e
ujbjlnZ6zAmHQWNyWWxyLmRkZKSqqgqTy3geP34sefXP//zPDt9sEIeTO9cDAAApI6YJtB9wHE00
AMgmIInth0c7GbcUjTPgyXzMCYdBY3IJjzlzy7N7aGpqkjLp8/mOHDmiHuZictlwB1xdXS1VzP/+
7//ap5ycnPyXf/mXM2fO8IwVANLWJ2c/4DiaaACQeViSeklCTEuS2Q+Pth+3tNNjthwGrY8Kk8vu
8gyYXMrz7ssvv3znnXc6OzstO+dmZmaOHTtWU1Oj33wGAEiPydkPOI4mGgBkHpakBowHAgH1Spxe
1zw82n7c0k6P2XIYtD4qTA6TI68wuTfNu+np6fPnz//qV7+6deuWXvp///d/ckP53nvvyf0l3yIB
gIxo+dw2AMj9rSZgcphc9uTdgwcPPvjggzNnzojDdXZ2vvvuu319fTgcALi/5XPtACBMjvIMGWly
7pzjz8n1LN7W29sr8Z9++imvqQIALR8mB29YnlOtBJmiHHtscjt91chyNj0XVlLMuwoAmBwmBykt
z6meYDdTlGOPTW6nWZMpOcj1DACYHCYHKS3PqS7YWXDhxDW5eLPm9fX1BYPB3Nzc0dHRW7duFRYW
GifvM8+OF7X9KNHExIQk9ng8paWld+7ciZpm4uvp6SkuLo5Z1+GkgVzPAIDJATV/5pZnrQQlJSVq
/jf5q3rRJHJ8fDwnJ0da/+XlZXt1yQLlSMbkLGfNk6XNzc0bGxvicJFIpLu7O2byPvvZ8cw/WFZU
wjc1NaWyLya9ms4vJtLhpIFczwCAyQE1f0aXZxW4cOFCX1+fBPr7+8UBVPy5c+ek3R8cHBRjsVGX
7FCOZEzOctY8Waq/xGg5eZ/NabBMdvz48dOnT0ueGseWGdProYjGSIeTBnI9AwAml3TbuaMdpWfw
jAtbTUiPyd2/f1+EIbr1HUH1wS+Jf/bsWXT7FL32E/5mtHIkY3KWs+bFm5De+DVIm9nxzD9Y0tfU
1KhPTepv59rP8ed84j+uZwDA5HZ9U5gcNX/6TU4oLCxU0hbTbRbdPq2wzYS/Ga0cyZic5ax5CU3O
fna8eD9YzsrAwEBBQUHS2Wo5aSDXMwDsw5bPPF750KFD6itxT58+LS0tjToe0xwv2aNHj8rKyqqr
q/X4pIRjrG3WlYBqXyVSz+tgGWm/l3hHax7nRM2fiSbX2NjY0tLS0NCg41dXV6NbfXJyxm3UJTuU
IxmTs5w1L6HJWc6OZ2Ny4XB4YmIi+moSGG276hmu82y1nDQQkwOAfdjymccrS8WopkaVBuyzzz6L
Oh7THC+ZNBDSHN67d08a15hV7AcqWa4rgcHBwej2uVYtI+33Eu9ozeOcqPkzqDxrJZAzmJube/Xq
VZ2gra1NAlJOpITbqEt2KEcyJpdw1jzLsOXseDYBuYUqKSmRjJAdqfyNGmbTc56tlpMGYnIAsA9b
PnPkrVu3VE+G/JVaN2HnR8Khz7qTTFrWmKX2A5Us15WAel5mHPBkGelwL9FE45yo+TOoPGslkPOo
x8apBHJ/IotOnjypOucSqktGK0cyJpehpHPSQK5nAHBhy2ceryxKpNTn4MGD8dJYtl72yaLbxyfp
gM1AJft1nUda7iXh0WJyGX1ncu/evYqKit09mxmkHNlvcnsyaSDXMwC4sOWzHK8sfnPx4sWzZ8/a
pDEH4iWbm5szCqJxFfuBSpbr6jHsGxsbUpPbRNrvxf5HYXKZbnI5OTlycvW/qiNt/yhH9pucG/IO
AMANLZ/leOWrV69KeHR01CaNORAvWXV1tQTu3r1r/NqobuRsBipZrit+qVpo45A4y0j7vdj/KEwu
000OMDlMDgD2RctnOV75u+++83q9esSYwzHN8ZI9evSopKSkrq5Oj09yOMbact3l5WXRO1mlpqbG
+O6qOdJ+L/Y/CpPD5DA54HoGAFo+8pman/KMyXE9AwDQ8lHzA+V5P5icnjqD6xkAgJaPmp/ynH06
kVaTS39NUVZW5toKi+sZADA5TA72tjw7TOlmnchyk3NzLnM9AwAmh8lBRphcFl8gcU1OAuPj4zk5
OVVVVcaZ9a5fv56bm2ucwC7e7Hjmqe7s5+ObmJiQRR6Pp7S09M6dO1HDtx/1BouLi6PbX4My70WO
QY45Ly/vypUrKT1zXM8AgMlhcpDS8hxv6gVLJchQnUihyZ07d25zc3NwcLCpqUlHmiewizc7njml
/Xx8kkzNeTw1NaWyOCaXh4eH1XNuY6R5L83Nzb29vRIpAUwOADA5N5A1o5So+V1icmYlyFydSKHJ
qdnNYua8M09gF292PHNK+5nyjh8/fvr0acl3vWJMLuuKwH5CPdmyHEl0qwsQkwMATG63nG9iYsLn
833yySdJbMFylBImB0mbnFkJMlcnUmhyRr21z1DnKW3m41tZWVFPaQOBwMzMjMNzaY7Ux5Dqm1Su
ZwDIRJNLGv3gKYl9Zc3DX2p+l5icTdHKOJ1IocmpD3CLkObn59v8VPvZ8aKO5+NTyKYGBgYKCgqS
zno5WiXRa2trmBwA7MOWz3KUs3ls0OLiYklJidTMehYvm9HMMSON1CLLcdLT09Pl5eUSKbWxeshl
XBeTg+RMTlr2HU3dkUE6kUKTa2trk8Dg4GBra6vNT7WfHS/qeD6+cDg8MTEhAeNTaglIDu4o61ta
Wnp7eyUgh23u+eN6BoCsb/ksRzmbxwadOnXqypUrs7OzeiyR/Whmc91rOU5aKvPbt29L4MaNG8Yh
N1mTz9T86SzPqidYiq606Q5NLuN0IoUm19/f7/P5Tp48aZ5ZL+aezGZ2vKjj+fjkNk7uDiWzJIE6
B0J9fb0cw46yXu4j5XjU1Ht+v5/rGbKKby9VHmi8aQxYL7ZdF7Ld5CxHOZvHBgUCAeNAomii0czm
utdynLT9Kpgc7Kg8KxuTsnr16lWH/WoZpxMpNLlMLwcjIyNVVVVcz5CdJpfEYkxu35icjnQ+ylnH
2IxmNq9ouS+5ae/q6mpoaAiHw5gcvGF53g86kSqTU+qaiTQ1NYm8y/EfOXJEPczleoaMoLLy0rev
nWvrnx/d6yUvFcy6T+5mo0pU2dhYaUxpXPdVmpfLY/7dtpkDCF+Gm5zDUc7mPjn70cxmLbMcJ11R
UdHd3T0+Pr60tITJQeaaXNp0IlUmB1zPkGYuaZXbErmFH8XKEBMjcAaTe51uS8VeeVv8dQ2Lt8fF
6iJkqMk5HOVcX18vaR4+fGgcJ2czmtmsZZbjpP1+/8LCgnhkS0uLcbSTGqVEzQ+ZYnIZWiYxOa5n
2DNedcS9Dhh4pVkWWvbawOI4mGldo+e9Xt0YCZltcg5HOS8uLh46dCgvL8/4UXub0czmgOU46bGx
sXA4rEYXGa0xcx/1UPNjcpgcJgfgXOW2idzrB57xTG67vBm1Lu66xiVbD2UNvXfbYyAl6Kfh9tks
52MHXaPZ9xyTmh+TA0yO6xkyUOVuapH7sb2POzwuQZ+c7brbVoljGrhcCs/yy9y3eYr946LKxh9x
/KA7C0Y5U/MDJpcNJpdBc/NxPUNKGnndU2Ns57ca9lfvQDgYJ2e/bswqKhTzxBWTSxUGjbYfkKhP
HC0fNT8mB29ocvYZmnCpRs/0YkMGzc3H9QypUbltr7AeiHkp1fqh6quEhndXLdZ9GRfzgDX+k1xI
0SneluXxXE0JX6LeU1o+an5MjrxKg8npsGic3++3l7kMOnlczwCwY7bJ2252ftLyUfNjcpTJbSan
3kgS8bp27Zr9FHuy9NGjR2VlZRJpnOPP8mQYp86wn5vPcvo/t+WdIi8vr+gV77777pEjR6oMNDQ0
fGTg3/7t3/7dQF9f3x8NjI+Pf2Vgfn7+8Sv+8Y9/UF4BMh6nfXK0fJgcJgdvZnJNTU1qkj7jB4Es
p9iTpZJYUt67d08SJDwZOsZ+bj776f9clXfyK7RvidT+9a9/NdrYn//8Z6Or9fT0GE3u448/Nnre
v/7rvxot8Fe/+pV2xFAoZHxULf/qRZLMuNaxY8eM2/z000/17j7//HPjwcixGQ/166+/frydFy9e
cJEA7CqOx8nR8mFymBy8icnl5+erlw9WV1ftp9iTpbp/ThI4NznLSB2wn/6P6/kf//iH9q35+Xmj
kE1OThp1TexNm5xYnVHyGhoajAoYiUSKtvP2228b9VH+NS6NMUhzB6SNRMpBxjNIeh8hq3k9FnJ3
v8C8o5bP/pMlDuvt/dkqY3KYXMaYnH4GGt3JdH7GtRLWCPZz89lP/8f1vCe8ePHCqFwxBmnugLSR
yGPHjsUzSOe9j0Zx/Pjjj+M9trbveqTfEdKO6Xtycb4OmAaTc7gUk8PkMLnMMzlpPtV8fGtra/ZT
7MnSubm56NYHRIwdaZYnwzhOzn5uPvvp/7ie9w82vY9GcRR1i/fY2r7r0djvaN/pGPPYOqbTMeHD
65iBj0gkJIEUy/fee8+m5Tt06JCabuvp06elpaVRqxHJ0fizNcSMjTYGzOOhLUdOxxtOrQKWA6Dj
HWFPT4/8XicfPaDmx+QwOQuTa2lp6e/vl0B7e7v9FHuyVK5YCdy9e9c8oM14MiYmJqSakL/qX/u5
+eyn/+N6hlRg3+kY89g6ptMx4cPrmIGP9hIpZT6eQSbd+8hj6yxAyqQqMHJ+LSvb1tZWVXUPDAx8
9tln0UQjku3HRhs3bh4PbTlyOt5war0X8wDoeEfY0dEhezTe/1PzY3KwA5NTd06hUEiuSfsp9tS9
WklJiaQ3z/Fn8z05+7n5LKf/w+Rgn0ikSFg8g0y69zHmsXXMk+sk+iBtJJLXrlPKhx9+KKdPzpex
W1fVordu3ZJiIAH5Oz09Ha91NAcsx0YbVzSPh7YcOR1vOLUKJBwAbTww9VzIbY06NT8mlzEmB8lc
z7s7gBkgxRifXCfRB2kjkTavXSfd+xjz8DrmvZn91gdp7pxTtbce5XLw4EEVn3BEsgpYjo22jLEf
JG0faTkA2v4IMTlMDjC5dF3PLwcxY3IAdiTd+xjz8DrmvZkk+iBtJNL5t3v2tvdRdc6pkXO69hYl
unjx4tmzZ9W/9iOS7cdGG6s783hoy5HT8YZT66XmX2F/hJgcJgeYXDrybsvituY+x+QA3EpMH6SN
RDr/do/z3seEX+3ZUR/kgwcP1K+YmJgwflNduHr1qoRHR0fVv5Yjks0By7HRxurOPB7acuR0vOHU
KmA5ANr+CDE5TA4wuTRezzxdBYBX7PSrPTvqg/zggw+0I/p8PmVyaiDyd9995/V69SAzyxHJ5oDl
2OiYd1djxkNbjpyON5xaBSwHQNsfISa3b1tYcA4mh8kBQEby8ccfG2tzMgSTy6Z8JhOSK5PUBZgc
ALidf/zjH++9956yt3/6p396/PgxLR8mh8lRJlNlcmroa3pI574wOQBIP19//bXugTt27Jj5KySA
yWFymNwu511ZWVnSp83mW3RvuC9MDgAytMoW/v3f/52WD5PD5CBNJud8g/ZfMBKN8/v99jKX5hOP
yQEALR8mB5Rnl5rc4uJiSUlJMBjUr7KrWfCKi4ujjufOM47DtVwl4Ux/xmM1ztmSxL64ngGAlg+o
+SnP+8XkTp06deXKldnZWaVuapmalS+6w7nzVMBylYQz/cWLSWJfXM8AQMsH1PyU5/1icoFAQH+O
SCfVrxTsaO48m1USzvTn5NQ63BfXMwDQ8gE1P+V5v5icvUUlMXee5SrOZ/qLiUliX1zPAEDLB9T8
lOf9YnKWfXI6nMTceZarJJzpz/ivcZxcEvviegYAWj6g5qc87xeTq6+vHxwcfPjwoXGcnF7N+dx5
4l5iafFWSTjTnw5PTEzI9uVv0vviegYAWj6g5qc87xeTW1xcPHToUF5env7whzFbnc+dJ0bo8/ni
rZJwpr9435NLYl9czwBAywfU/JTn/WJywPUMALR8QM1PecbkuJ4BAGj5qPmB8ozJcT0DANDyUfNT
ngGT43oGAFo+oOanPGNy5B3XMwDQ8lHzA+UZk+N6BgCg5aPmB8qzm01OT/aVBtKwL65nAKDlw+SA
8pxVJme/ellZWdLbsfm23Bvui+sZALKjNof0QM1PeXZzmUytyTnfuP18D6Jxfr/fXubSoPNczwBA
H8Y+7/+ANPB3cMw2kzNWCsbI8fHxnJycqqqq5eVlFSmB6upqUatr167plNPT0+Xl5V6vNz8/f2ho
yOjX0VdTO8jS2tpaCdtsx/J4otvnYE1iX1zPAIDJATU/JrcfTe7cuXObm5uDg4NNTU0qUgLDw8MS
aZwCNRwO3759WwI3btzQ89nrpbLK06dPo1uTbslaNttx0kuXxL64ngEAkwNqfkxuP5rcs2fPJLC+
vq6dKT8/X71esLq6almVmLeZl5enl4ZCISfbcRLjfF9czwCAyQE1P2RlEU1gcjpSP9zUAWOClZWV
rq6uhoaGcDhs+ahU4/F4bLbjJCaJfXE9AwAmB9T8sC9Mbn193Ri5urqqIvPz81VkKBTa2NiQwNra
mk5ZUVHR3d09Pj6+tLRk3qbuzzNiuZ14lZRxnFwS++J6BgBMDqj5IZtNTn3pY3Nzs7W11ahHbW1t
EhgcHJR4FdnS0tLf3y+B9vZ2ndLv9y8sLIjwGQe9yTbF0qJbY9eePHkigZGRkUgkYrMdy0pqYmJC
ti9/k94X1zMAYHJAzQ/ZbHKq0ysQCFy9etVociJbPp/v5MmTqnMu+url0FAoJHqnU46NjYXD4WAw
ePnyZR1ZX18v60a3nofW1tbK9ktLS+fn5222Y/mQNOZ7cknsi+sZADA5oOaHbDY5agquZwDA5ICa
H7LK5FQvF3A9AwAmR81PbkDmmRxwPQMAJkfNT80PmBzXMwAAJkfND4DJcT0DAGBy1PwAmBzXMwBg
ckDND5gc1zMAACZHzQ/gbpNzmNL4HTi/33/06NGFhYXsqIy4ngEAk8PkALLf5HR4fX29q6vLfqIF
TA4AAJOj5gd4U5OTQE9PT3FxsYSXl5dramq8Xm91dfXKykpMraHmZpCltbW1Eo5ZGlO5bG5u6vlS
k9gs1zMAACZHzQ/gyOSGh4dFvCTc2Ng4ODgogaGhoXPnzsXUGk1NTU+fPo1uzZrV0tJiX7kMDAwc
PnxYhd9ks1zPAACYHDU/gJ3JKY0TcnNzVXh9fT0YDMbUGnl5eXr9UChksUXDfKm//e1vlZ+94Wa5
ngEA4lW2kFKo+SFjTM7yVk8/G7Wc297j8cS7TZyYmCgtLV1bW9uVzWJyAADx+DukBUoaZIzJBYNB
1Xm2sbERCARiEujutHhb1OGBgYGGhoZd2SwmBwCAyWFyAI5M7uzZs+Pj49H4A9qePHkigZGREfN7
qTFDN2pqasbGxt58s5gcAAAmh8kBODK55eXl6upqr9crHmZ+yVRiamtrZWlpaen8/HzM0hiTEzmT
ZOvr68ltFpMDAAAASGxygMkBAAAAJofJAQAAAGBymBwAAAAAJofJAQAAACaHyWFyAAAAgMlhcgAA
AACYHCYHAAAAmBxgcgAAAIDJYXIAAAAAmBwmBwAAAIDJYXIAAACAyWFymBwAAABgcpgcAAAAACaH
yQEAAAAmB5gcAAAAZJbJgXMwOQAAAHCXyZELzjMLkwMAAABMDpMDAAAAwOQwOQAAAMDkAJMDAAAA
TG6fmNzNRvUSROWlb+1W+vZSZeNN8g4AAAAwOZeY3OzsXy5VHlCC9q0OWUncgcrGH4mbBAAAAACT
S7fJ/aFRu5mNyr2yOfteOwAAAABMLo0m95f2ytd6drMxrqvd3BK+m410yQEAAAAm5xaT+0P9AUcm
BwAAAIDJuc3knPbJAQAAAGBybjM55+PkAAAAADA5l5ncX/SLDIgcAAAAYHKZZHLW35PTTofcAQAA
ACbnbpMDAAAAwOQwOTMJuvdsO/3oEQQAAMDkwBUml8RiTA4AAACTgxSZnOHzJeJcW//86F4vealg
1n1yemSeYfqv2HVfpXm5PObfbZs5gPABAABgcpjcjrikVW5L5BaMn6MzC5zB5F6n21KxV94Wf13D
4u1xsboIAAAAmJxb+Oqrr9xscq864l4HDLzSLAstM075ZelgpnW3fbJYr853jAEAALLL5CA9bFe5
bSL3+oFnPJPbLm9GrYu7rnGJ8XMprx/IonRcZll6lQEA7J8mxvjP3zMfXaGnekdJtOXbeuVuapH7
0bfiDo9L0Cdnu+62Vaygey6NJkcmkM8AAJhcAlpaWrTJnTx50q0m97JT7KVEGTvbvn01c4TDcXL2
68asokIxT1wxOQyDfAYAwOTcwIMHD6Qe7+zslL99fX3y97//+7/daXKvrcsgdtteSrV+qPoqoeHd
VYt1X8bFPGCN/yQXMAzyGQAgO0wuo3n77bdVPa7+6n9pY4Czv3/ymVlYAACTy0gmJyelEn/8+LFu
NV+8eKE652jLgbOPyQEAYHJur8E/+uijmFbz888/l7AoHW05cPYxOQAATM6lHDt2zNhSxoSLiooS
rJ+WL+TSlmNygMkBAGByFoirTU5OWraajx8/TmByL8f/Y3LA2cfkAAAwuYxqNbcsbuvTbpgccPYx
OQAATC4jW02ergJnH5MDAMDkMDnacuDsY3IAAJgcJgeYHGByAACYHCYHmBwmBwCAyWFytOXA2cfk
AAAwOUwOMDnA5AAAMLmMajVpyzE5wOQAADA5TA4ok4DJAQBgchwVcPZ3iXv37lVVVekfu1e/F5MD
AEyOVpO2HPby7I+Pjx85csRJpNt+4JuUcPl18hudRGJyAAD7wuTcCaUNk4vH5ubm1atXDx06ZCwq
5kiJaW1tzdlCAhsbG7rAj46OHj58OBQK3bhxI0atdFgFhoaGIpFIIBDo6uq6cuVKbm5uQUGBciab
7dfW1r7//vvy79LSUlVVld/v93q9ZWVlU1NTPp/PWMiNu25ra5MdydY6OjqMB2N5tPJL+/v75RiM
KWMiMTkAgOw3OYDMMrkvvvhCXErSiCqJXS0sLMSL7OzslJhr165dv35dAhcuXNDG89lnn83MzEig
sLDQ3uREqhYXF1VYTEu2rNey2b6o3srKivwrxzM2NiYBtRE5yHi7+/3vfy+Bvr4+8VEJyK+Id7Ry
DLK0vLxcbVB+e7xITA4AAJMDcJfJydJ33nlnamoqYaRyu/X19c3NTQkUFRVpN/rhhx9U2Ov12pvc
ixcvdHhtbU2FPR6P/fZV/5zi/v377e3tyrHUipa7E0tTWxNinC/maDXyew8ePBiTXZaRmBwAACYH
4AqT++KLL5T0RCKRvr6+58+fx4sUbTI+r7exKOeRxnDC7QtXrlyRf0+cOPHNN9/Yb1kszRhpo5ir
q6v9/f2HDx9WvXQ9PT3xIjE5AABMDsBdJhfdGqA2MDAQDoeN3VTmyFAoJOGYQWM2TiaBtbU15yaX
cPuCGhW3uYX9lnUPn+qTM/bwWTqf/NKrV6/qvVtGYnIAAJgcgOtMTjMxMWF+TVVHdnR0yKZE7+bm
5iRw9OjReG5UXFwsgZmZGbWKQ5NLuH3tZ7Ozs/39/XpRIBCIeW4rgQsXLkhAkqlxct3d3fH2Kzua
nJyM+dWWkZgcAAAmB+Bek7NnY2NDvVvq8/nq6uqePXsWz43Gx8dFuQ4ePKheLHBocgm3L4yOjubl
5Ym6SUq96MaNG7JKjPnJ1trb29WbsJ2dnTb73cV8xuQAAJMDAJeaHGByAACYHAAmh8kBAGByAIDJ
YXIAAJgcACYHmBwAACYHgMlhcpgcAGByAIDJYXIAAJgcAGBymBwAACYHgMntzsHoybj8fn8kEpmd
nbVPjMkBAGByAJici0xOhe/evSvh8vJyTA4AAJMDgAwzuahhbnuhra0tEAjk5OR0dHTEJN7c3FTT
PwgS2NjYwOQAADA5AExuL03uzp07Eo5EIhL+/e9/L+G+vj41TWpXV5cxcWdnpwSuXbt2/fp1CVy4
cAGTAwDA5AAwub0xOU1tbe3S0pLEFxYWyr/rW0igoKDAaHLyr1q6ubkpgaKiIkwOAACTA8Dk9sbk
JDA1NeXxeCKRyA8//CD/er1e49z26pGrTiwpjf4n/2JyAACYHAAmt2cmJ1y+fFnCbW1tUUOvm+qT
U71uOnEoFJLA5uamy/MZkwMATA4A9ovJCaWlpR6P59GjRxcuXJD4/v5+NU6uu7vbmLijo0MCAwMD
c3NzEjh69CgmBwCAyQFgcntschcvXpR/T5w4sbGx0d7ert5O7ezsjEksS9W7qz6fr66u7tmzZ5gc
AAAmB4DJASYHAIDJAWBy5DMmBwCYHABgcpgcAAAmBwCYHCYHAIDJAWBygMkBAGByAJgcJgcAgMkB
ACaHyQEAYHIAmBxgcgAAmBwAJkc+Y3IAgMkBACaHyQEAYHIAgMlhcgAAmBwAJgeYHAAAJgeAyWFy
AACYHABgcpgcAAAmB4DJASYHAIDJAWBymBwmBwCYHABgcpgcAAAmBwDKMCA9YHIAgMkBwO6bHJmQ
nnzG5AAAkwMATA6TAwDA5AAAk8PkAAAwOQBMDjA5AABMDgCTw+QAADA5AMDkMDkAAEwOAJMDTA4A
AJMDwOQwOUwOADA5AMDkMDkAAEwOADA5TA4AAJMDwOQAkwMAwOQAMDlMDgAAkwMATA6TAwDA5AAw
OcDkAAAwOQBMDpPD5AAAkwMATA6TAwDA5AAAk8PkAAAwOQBMDjA5AABMDgCTw+QAADA5ANhlk0tF
SkwOAACTAwB3mRxgcgAAmBxAWk1uenq6vLzc6/Xm5+cPDQ2pyOXl5erqar/ff+3aNZ1SAn19fcFg
MDc3d3R09NatW4WFhbLi5ORkzDYl0NPTU1RUZFyKyVHqAACTA4BdNrlwOHz79m0J3LhxQyxNRTY1
NQ0PD29ubra0tBj9rLm5eWNjQxwuEol0d3dLAhE10TWzyXV0dMQsxeQodQCAyQHALpucZWR+fr54
mARWV1eNfra2tqbDonRmgbNZislR6gAAkwOAXTa5lZWVrq6uhoaGcDisI40daWZRixdOmBKTAwDA
5ABgN02uoqKiu7t7fHx8aWlJR4ZCIdWptra2hslhcgAAmByAS03O7/cvLCysr68bh8RJuL+/XwLt
7e2YHCYHAIDJAbjU5MbGxsLhcDAYvHz5so58/vx5XV1dKBQaHBzE5DA5AABMDsClJgeYHAAAJgeA
yQEmBwCAyQFgcpgcAAAmBwCYHCYHAIDJAWBygMkBAGByAJgcJgcAgMkBgBtMTs3oBZgcAAAmB5B5
JldWVkZOYnIAAJgcQEaaHI9oMTkAAEwOYC9NbnFxsaSkJBgMjo6Omv1MhycmJrxer8fjKS0tvXPn
jlqkkPDy8nJNTY0kqK6uXllZ0ev29fXJlnNzc2Xjt27dKiwslDSTk5MqgZpJQmJqa2slrNfq6ekp
Li7G5AAAMDkASGByp06dunLlyuzsrJYnS5MT3xoaGpLA1NSUOWVjY+Pg4KAEJM25c+f00ubm5o2N
DXG4SCTS3d29ubkpGiebUgmampqePn0a3ZoxrKWlRa81PDycNSPwMDkAwOQAIIUmFwgERLYsFxnD
x48fP336tGicMbFempubq9xrfX09GAzqpWtrazqsV9Rr5eXl6U2FQiG9NJtepMDkAACTA4AUmpx5
rJulya2srKjnp2J+MzMzNhvRXW6W24lZS+PxeOIdDyYHAIDJAYC1rtn0ya2vr8d41ebm5sDAQEFB
QUzKYDCoOtJkU7JBhyane+/ieSQmBwCAyQGAncnV19cPDg4+fPhQj35TLyWImbW2tupk4XB4YmJC
AsaBbhJQz0/Pnj07Pj4eNY2Tsze5pqamJ0+eSGBkZCQSiWByAACYHADszOQWFxcPHTqUl5enXylV
rhYIBK5evaqTTU9Pl5SUeDweWaSUTlmgz+eLbr27Wl1dLYtqamqM767am5ykrK2tlbVKS0vn5+cx
OQAATA4AdmZygMkBAGByAJgcYHIAAJgcACaHyQEAYHIAgMlhcgAAmBwAJgeYHAAAJgeAyWFyAACY
HABgcpgcAAAmB4DJASYHAIDJAWBygMkBAGByAOk0ueXl5ZqaGq/XW11draZnOHTo0NOnTyUwNzcn
yaanpyUsMQcPHlQr9vT0FBUVqUm91EaeP39eV1cnMbW1tRLWu5CUehIwTI5SBwCYHADsssk1NjYO
Dg5GDVOmtra2qpjLly8XFBR0d3dLuL+/v7m5Wa3Y0dGxublpnIC1qalJyd/Y2FhLS4vexfDwsKTE
5DA5AMDkACAlJpebm6tka319PRgMSmBqaqqhoSG6Na1qZ2dnTU2NCo+Pj6sVNzY2YjaSl5entxwK
hfTSfa5xmBwAYHIAkFqTMw6YU31sol/5+fkSkL8ibX6/X/4GAgElcMb0xo1oPB6PecuYHCYHAJgc
AOy+yQWDQdVzpnRNRZ48ebK/v1/1zNXW1nZ0dBw/ftzsZ8aN2OwCk8PkAACTA4CUmNzZs2fVY1M9
Ti66NSquuLhY/kr4iy++KCgo6O3ttTG5pqamJ0+eSGBkZCQSiWBymBwAYHIAkA6TW15erq6u9nq9
NTU16t1VQbRMEig5m56elvDDhw9tTE5WrK2tlY2UlpbOz89jcpgcAGByAJAOkwNMDgAAkwPA5ACT
AwDA5AAwOUwOAACTAwBMDpMDAMDkADA5wOQAADA5AEwOkwMAwOQAAJPD5AAAMDkATA4wOQAATA4A
kwNMDgAAkwPA5DA5AABMDgAwOUwOAACTA8DkAJMDAMDkADA5TA4AAJMDAEwOkwMAwOQAMDnA5AAA
MDkATA4wOQAAGhgATA6TAwDA5AAAk8PkAAAwOQBMDjA5AABMDsAthgHpAZMDAEwOAHbf5MiE9OQz
JgcAmBwAYHKYHAAAJgcAmBwmBwCAyQFgcoDJAQBgcgCYHCYHAIDJAQAmh8kBAGByAJgcYHIAAJgc
ACaHyWFyAIDJAQAmh8kBAGByAIDJYXIAAJgcACYHmBwAACYHgMlhcgAAmBwAYHKYHAAAJgeAyQEm
BwCAyQFgcpgcJgcAmBwAYHKYHAAAJgcAmBwmBwCAyQFgcoDJAQBgcgCYHCYHAIDJAYBTw4D0gMkB
ACYHACnk75AWKGkAgMkBACaHyQEAYHIAgMlhcgAAmBwAAAAAaP4fUkocyHV2GSEAAAAASUVORK5C
" />

<p>
After reading the problem set and analyzing the different aspects of our system we could draw the class diagram above.<br>
Classes : 
<ul>
	<li>User : class that represent different users (owners, tenants and admins) and we differentiate between them using the role attribute. other attributes are connexion informations and personal information. valid is a boolean to tell if an admin has approved a user or not</li>
	<li>Property : class that will contain informations about the property (price, location , available or not , valid or not...) the available attribute becomes false if the property is rented. valid attribute becomes true when an admin validates a property.</li>
	<li>Attachment: is any document that we attach with property , it may be an image , video or pdf.</li>
	<li>Review : represents what a customer thinks of a property and it is always attached with a rate (a point between 0 and 5)</li>
	<li>Rate : a point between 0 and 5 that how a customer is satified of a service.</li>
	<li>Role: an enumeration to represent the 3 roles of our model (owner, admin , customer)</li>
</ul>
Relations between classes : 
<ul>
	<li>User and Property : there is 3 different relations depending on the role of user : 
		<ol>
			<li>if user is owner : so it's an aggregation, an owner can create 0 or more properties</li>
			<li>if user is customer : so it's a one to many relationship, an customer can rent 0 or more properties</li>
			<li>if user is admin : so it's a one to many relationship, an admin can validate 0 or more properties created by owners</li>
		</ol>
	</li>
	<li>User and User : this relationship is when a user is an admin and can validate 0 or more users (owners, customers and admins). It's a one to many relationship</li>
	<li>Property and attachment: every property can have or not some attachment, so it's aone to many relationship</li>
	<li>Property and Review : A property can be reviewed by costumers , so we have a one to many relationship between a property and review</li>
	<li>Review and Rate : when customer posts a review , he must give one and only one rate, so a one-to-one relationship is between rate and review</li>
	<li>Review and User : when user is a customer , he can give reviews to any property , so one-to-many relationship between user and review</li>

</ul>
</p>
</BODY>
</HTML>