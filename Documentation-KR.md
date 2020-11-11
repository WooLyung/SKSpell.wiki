## Summary
  * [Events](#events)
  * [Types](#types)
  * [Effects](#effects)
  * [Expressions](#expressions)

## Events
 
### On Spell Seed Update
매 틱마다 스펠이 업데이트 될 때 실행됩니다.
 
```java
on spell seed update:
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] spell [seed] updat(e|ing) [event]
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-spell
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="이벤트 캔슬 가능 여부">Cancellable</div></th>
  <td>false</td>
</table>

## Types
 
### Spell
스펠 (시드)는 SKSpell에서 가장 중요한 타입입니다.
스크립트로 만들 모든 스펠은 스펠 시드를 기반으로 생성되며, 매 틱마다 스펠 업데이트 이벤트에 의해 불러와집니다.
스펠은 SKSpell 플러그인에 의해 관리되며, 서버가 닫히거나 스펠 삭제 이펙트를 실행시키지 않는 이상 사라지지 않습니다.
스펠은 이름이나 좌표, 주인과 같은 여러 프로퍼티들과 스크립터가 원하는 여러 프로퍼티들을 내장시킬 수 있습니다.
 
```java
set {_spell} to new spell seed ownered by player in {_loc} named "line"
set vector property "dir" in {_spell} to {_dir}
```

</p></details>
<details><summary>Properties</summary><p>
 
```java
Name, Time, Owner, Location, Few type of properties using by key
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
</table>

## Effects
 
### Delete Spell Seed
스펠 시드 매니저에서 스펠 시드를 삭제합니다.
 
```java
delete spell %spell%
```
<details><summary>Syntaxes</summary><p>
 
```java
(del[ete]|remove) spell [seed] %spell%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
</table>

### Set Property In Spell Seed
스펠 시드의 사용자 지정 프로퍼티를 설정합니다.
 
```java
set number property "PI" in {_spell} to 3.14
```
<details><summary>Syntaxes</summary><p>
 
```java
set %type% property %string% in %spell% to %value%
```
</p></details>
<details><summary>Support Types</summary><p>

```java
integer, number, location, string, vector, entity, spell
```

</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
</table>

### Delete Property In Spell Seed
스펠 시드의 사용자 지정 프로퍼티를 삭제합니다.
 
```java
delete number property "PI" in {_spell}
```
<details><summary>Syntaxes</summary><p>
 
```java
(del[ete]|remove) %type% property %string% in %spell%"
```
</p></details>
<details><summary>Support Types</summary><p>

```java
integer, number, location, string, vector, entity, spell
```

</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
</table>

## Expressions
 
### Create Spell Seed
새로운 스펠 시드를 생성합니다.
 
```java
set {_spell} to create spell
```
<details><summary>Syntaxes</summary><p>
 
```java
(new|create|summon) spell [seed]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spell</td>
</table>
 
### Vector Added Location
위치에 벡터를 더한 새로운 위치를 반환합니다.
 
```java
set {_loc} to vector {_vec} added {_loc}
```
<details><summary>Syntaxes</summary><p>
 
```java
vector %vector% added %location%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>location</td>
</table>

### All Spells
스펠 시드 매니저 속 모든 스펠들을 반환합니다.
 
```java
set {_spells::*} to all spells
```
<details><summary>Syntaxes</summary><p>
 
```java
all (spells|spell seeds)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spells</td>
</table>

### Spell Seed Named Name
스펠이 생성될 때 스펠의 이름을 설정합니다.
 
```java
set {_spell} to create spell named "spell"
```
<details><summary>Syntaxes</summary><p>
 
```java
%spell% named %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spell</td>
</table>

### Spell Seed In Location
스펠이 생성될 때 스펠의 위치를 설정합니다.
 
```java
set {_spell} to create spell in player's location
```
<details><summary>Syntaxes</summary><p>
 
```java
%spell% in %location%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spell</td>
</table>

### Spell Seed Ownered By Entity
스펠이 생성될 때 스펠의 주인을 설정합니다.
 
```java
set {_spell} to create spell ownered by player
```
<details><summary>Syntaxes</summary><p>
 
```java
%spell% ownered by %entity%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spell</td>
</table>

### Spell Seed's Name
스펠의 이름입니다. 변경 가능합니다.
 
```java
set {_name} to event-spell's name
```
<details><summary>Syntaxes</summary><p>
 
```java
name of %spell%
%spell%'[s] name
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>String</td>
</table>

### Spell Seed's Owner
스펠의 주인입니다. 변경 가능합니다.
 
```java
set {_owner} to event-spell's owner
```
<details><summary>Syntaxes</summary><p>
 
```java
owner of %spell%
%spell%'[s] owner
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Entity</td>
</table>

### Spell Seed's Location
스펠의 위치입니다. 변경 가능합니다.
 
```java
set {_loc} to event-spell's location
```
<details><summary>Syntaxes</summary><p>
 
```java
location of %spell%
%spell%'[s] location
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Location</td>
</table>

### Spell Seed's Time
스펠이 생성되고 지금까지의 흐른 시간입니다. 변경할 수 없습니다.
 
```java
set {_time} to event-spell's time
```
<details><summary>Syntaxes</summary><p>
 
```java
time of %spell%
%spell%'[s] time
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="해당 기능이 추가된 버전">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Number</td>
</table>