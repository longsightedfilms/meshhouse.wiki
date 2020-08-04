Welcome to the meshhouse wiki!

### Update from <0.2.6 to 0.2.7
Because I split databases to local and remote in databases.json (file with all available databases and it's settings), after update or *delete databases.json* or update it manually (instruction for Windows):
* Find databases.json in **C:\Users\User\AppData\Roaming\meshhouse\**
* Open in text editor **databases.json**
* Your file looks like next:
```json
"databases": [
			{
				"title": "MeshHouse",
				"color": "#32a5e3",
				"icon": "@/meshhouse.svg",
				"url": "meshhouse",
				"background": "",
				"path": null,
				"count": 0,
				"localDB": false,
				"totalsize": 0,
				"disabled": true
			},
			{
				"title": "Defenders of Skyrim",
				"color": "#3F51B5",
				"icon": "",
				"url": "defenders-of-skyrim",
				"background": "C:\\Users\\Makarov\\AppData\\Roaming\\meshhouse\\imagecache\\backgrounds\\defenders-of-skyrim.webp",
				"path": "H:\\TES.Long-Sighted Films\\Mods\\Defenders of Skyrim\\Assets",
				"localDB": true,
				"disabled": false,
				"count": 66,
				"totalsize": 16161940345
			},
			{
				"title": "Paladins",
				"color": "#1ad814",
				"url": "paladins",
				"icon": "",
				"background": "",
				"path": "H:\\Meshhouse\\Paladins\\Characters",
				"localDB": true,
				"disabled": false,
				"count": 8,
				"totalsize": 69742592
			}
		],

```
* Move database with "title": "MeshHouse" to
```json
"databases": {
	"integrations": {
		"meshhouse": {database}
	}
}
```
* Move other databases to
```json
"databases": {
	"local": [
		{database1},
		{database2},
	]
}
```
* Finally your file should looks like
```json
{
	"databases": {
		"local": [
			{
				"title": "Defenders of Skyrim",
				"color": "#3F51B5",
				"icon": "",
				"url": "defenders-of-skyrim",
				"background": "C:\\Users\\Makarov\\AppData\\Roaming\\meshhouse\\imagecache\\backgrounds\\defenders-of-skyrim.webp",
				"path": "H:\\TES.Long-Sighted Films\\Mods\\Defenders of Skyrim\\Assets",
				"localDB": true,
				"disabled": false,
				"count": 66,
				"totalsize": 16161940345
			},
			{
				"title": "Paladins",
				"color": "#1ad814",
				"url": "paladins",
				"icon": "",
				"background": "",
				"path": "H:\\Meshhouse\\Paladins\\Characters",
				"localDB": true,
				"disabled": false,
				"count": 8,
				"totalsize": 69742592
			}
		],
		"integrations": {
			"meshhouse": {
				"title": "MeshHouse",
				"color": "#32a5e3",
				"icon": "@/meshhouse.svg",
				"url": "meshhouse",
				"background": "",
				"path": null,
				"count": 0,
				"localDB": false,
				"totalsize": 0,
				"disabled": true
			}
		}
	},
}
```

I hope that other changes would be not breaking.