## Config.xml

**List of Keys**
| Key Name | Description |
|---|---|
| `Config` | Wraps the rest of the config keys. |
| `UIName` | Name delivered through the config endpoint to the UI. On the frontend this is displayed in the top left corner. |
| `UILogo `| Filename delivered through the config endpoint to the UI. On the frontend this is displayed in the top left corner.  Logo must be in static_files and it must include the file extension. |
| `ServerAddress` | The address that the server will bind to / listen on. |
| `BindPort` | The port that the server will bind to / listen on. |
| `CommandStart` | The left side of the command that will be run when the playnow endpoint is activated. **`left_side_command`** `concatenated command that is posted` `right_side_command`. **Will be reworked** |
| `CommandEnd` | The right side of the command that will be run when the playnow endpoint is activated. `left_side_command` `concatenated command that is posted` **`right_side_command`**. **Will be reworked**|

**Sample Config**
```
<Config>
	<UIName>
	        AlexBox
	 </UIName>
 	<UILogo>
		logo.png
	</UILogo>
	<ServerAddress>
		0.0.0.0
	</ServerAddress>
	<BindPort>
		1985
	</BindPort>
	<CommandStart>
                echo 'I got a	
        </CommandStart>
 	<CommandEnd>
                ';
	 </CommandEnd>
</Config>
```