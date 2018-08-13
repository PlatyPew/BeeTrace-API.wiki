# Developers
BeeTracé comes with it's own set of APIs written in NodeJS, which allows for the easy dockerisation of HoneyPy and the controlling of Snort

## HoneyPy API
- [help](#help---shows-api-documentation)
- [create](#create---creates-a-honeypot-on-a-virtualised-host)
- [remove](#remove---removes-honeypot-and-virtualised-host)
- [edit](#edit---allow-honeypot-configuration-editing)
- [status](#status---sets-the-status-of-honeypot)

***
### help - shows API documentation
**USAGE:**
`.help.function`

**EXAMPLE:**
_List all functions_
```javascript
.help.list;
```
**EXAMPLE:**
_Show help for Create function_
```javascript
.help.create;
```
**LIST:**
- `list`
- `create`
- `remove`
- `edit`
- `status`
- `purge`
***

### create() - Creates a honeypot on a virtualised host
**USAGE:**
`.create(service, host, name, callback);`

**EXAMPLE:**
_Create a container with random name_
```javascript
.create("services.common.profile", "192.168.0.10/24", null, function (err, json, msg) {
	if (err) throw err;
	console.log(json); // Prints json information of honeypot created
	console.log(msg); // Prints if honeypot creation is successful
});
```
**EXAMPLE:**
_Create a container with assigned name_
```javascript
.create("services.common.profile", "192.168.0.10/24", "my-honey-pie", function (err, json, msg) {
	if (err) throw err;
	console.log(json); // Prints json information of honeypot created
	console.log(msg); // Prints if honeypot creation is successful
});
```

***

### remove() - Removes honeypot and virtualised host
**USAGE:**
`.remove(name, callback);`

**EXAMPLE:**
_Remove a container by name_
```javascript
.remove('my-honey-pie', function(err, json, msg) {
	if (err) throw err;
	console.log(json); // Prints json information of honeypot removed
	console.log(msg); // Prints if honeypot was successfully removed
});
```

***

### edit() - Allow honeypot configuration editing
**USAGE:**
`.edit(currentName, newServiceProfile, newHost, newName, callback);`

**EXAMPLE:**
_Change container's name, service and profile_ (Reuse values for arguments that have to be kept the same)
```javascript
// Null is also accepted in the newName parameter to randomly generate a new name
.edit('my-honey-pie', 'services.edited.profile', 'my-honey-pie-two', function(err, json, msg) {
	if (err) throw err;
	console.log(json); // Prints json information of honeypot removed
	console.log(msg); // Prints if honeypot was successfully removed
});
```

***

### status() - Sets the status of honeypot
**USAGE:**
`.staus(status, callback);`

**EXAMPLE:**
_Sets the status of honeypot_
```javascript
.status(.RESTART, 'my-honey-pie',function (err, msg) {
	if (err) throw err;
	console.log(msg); // Prints if honeypot status was successfully set
});
```
**LIST:**
_List of variables to use to set honeypot status_
```javascript
{
	START: 1,
	STOP: 2,
	RESTART: 3
}
```

***

### purge() - Removes all honeypots and virtualised hosts
**USAGE:**
`.purge(callback);`

**EXAMPLE:**
_Removes every running honeypot container_
```javascript
.purge(function (err, json, msg) {
	if (err) throw err;
	console.log(json); // Prints json information of honeypot removed
	console.log(msg); // Prints if honeypot was successfully removed
});
```
***
