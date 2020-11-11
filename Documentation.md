## Summary
  * [Events](#events)
  * [Types](#types)
  * [Effects](#effects)
  * [Expressions](#expressions)

## Events
 
### On Spell Seed Update
Called when every tick with spell seed.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="It means if you can cancel this event from happening or not.">Cancellable</div></th>
  <td>false</td>
</table>

## Types
 
### Spell
Spell (Seed) is very important type in SKSpell.  
Every spell is implemented based on spell seed, and called every tick by spell update event.  
Spell is managed by SKSpell plugin, never be deleted without when shutdown server, delete spell event.  
Spell can have varius property like name, location, owner, anything skripter want to use.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
</table>

## Effects
 
### Delete Spell Seed
Delete spell seed in spell seed manager.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
</table>

### Set Property In Spell Seed
Set few type's value of property in spell seed by key.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
</table>

### Delete Property In Spell Seed
Delete property in spell seed by key.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
</table>

## Expressions
 
### Create Spell Seed
Create New Spell Seed.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spell</td>
</table>
 
### Vector Added Location
Return vector added location.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>location</td>
</table>

### All Spells
Get all spells in spell seed manager.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spells</td>
</table>

### Spell Seed Named Name
Set Spell seed's name when create spell.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spell</td>
</table>

### Spell Seed In Location
Set Spell seed's location when create spell.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spell</td>
</table>

### Spell Seed Ownered By Entity
Set Spell seed's owner when create spell.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>spell</td>
</table>

### Spell Seed's Name
Returns the spell seed's name. Can be changed.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>String</td>
</table>

### Spell Seed's Owner
Returns the spell seed's owner. Can be changed.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Entity</td>
</table>

### Spell Seed's Location
Returns the spell seed's location. Can be changed.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Location</td>
</table>

### Spell Seed's Time
Returns the spell seed's living time. Cannot be changed.
 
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
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Number</td>
</table>