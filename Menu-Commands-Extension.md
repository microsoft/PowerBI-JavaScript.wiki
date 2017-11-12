## Context menu and Options menu
Power BI visuals have two menus: context menu and options menu.

Options menu is opened by clicking the three dots icon on the top corner of a visual. Example:
![image](https://user-images.githubusercontent.com/23071967/32697314-64b0745c-c796-11e7-9506-f014bcde2c65.png)


Context menu is opened by right click on a data point. Example:
![image](https://user-images.githubusercontent.com/23071967/32697308-3d652ae6-c796-11e7-9de1-b23c27aba258.png)

Both menus can be extended using command extensions.
To extend the menus, define and pass extension object in settings object in embed configuration. See [Embed Configuration Details](https://github.com/Microsoft/PowerBI-JavaScript/wiki/Embed-Configuration-Details) page for more details.

	```javascript
	var embedConfig = {
		...
		settings: {
			extensions: [...]
		}
	};
	```

You can use updateSettings method to update the added items any time while the report is loaded. See [Update Settings](https://github.com/Microsoft/PowerBI-JavaScript/wiki/Update-Settings)

## Extensions interfaces

	```javascript
	export type Extensions = IExtension[];
	
	export interface IExtension {
	    command?: ICommandExtension;
	}
	
	export interface IExtensionItem {
	    name: string;
	    extend: IExtensionPoints;
	}
	
	export interface ICommandExtension extends IExtensionItem {
	    title: string;
	    icon?: string;
	}
	
	export interface IExtensionPoints {
	  visualContextMenu?: IMenuExtension;
	  visualOptionsMenu?: IMenuExtension;
	}
	
	export interface IExtensionPoint {
	}
	
	export interface IMenuExtension extends IExtensionPoint {
	    title?: string;
	    icon?: string;
	}
	```


## UML Diagram
![image](https://user-images.githubusercontent.com/23071967/30875987-d8eb454e-a2fd-11e7-89a8-1033dcad09fa.png)


## How it works
1) Define Extensions array which contains commands you want to populate on report visuals. For each command define:

* Command name
* Text
* Icon
* Extension points: extension points are points you want to attach the command to. Currently, two extension points are supported: visual context menu and visual options menu. You can decide to attach the command to one of them or both. Each extension point can be customized with different text and icon.

	```javascript
	extensions: [
        
		{
            command: {
                name: "command name",
                title: "command title",
                icon: "data:image/png;base64,iVBORw0KGgoAAAANSUhEU...AAABJRU5ErkJggg==",
                extend:
                {
                    visualContextMenu: {
                        title: "context menu title",
                    },
                    visualOptionsMenu: {
                        title: "options menu title",
                    }
                }
            }
        }
		
	]
	```

2)	Pass Extensions object in settings object in report load. See full example below.
	
3)	When end users of the app clicks on an item added by extension defined in #1, commandTriggered event will be raised.

4)	Listen on commandTriggered event using report.on and implement event handler.

	```javascript
	report.on(“commandTriggered”, function(command) {
		// Handler code
	});
	```

## Full code example

	```javascript
	// Get models. models contains enums that can be used.
	var models = window['powerbi-client'].models;
	
	var embedConfiguration = {
		type: 'report',
		id: '5dac7a4a-4452-46b3-99f6-a25915e0fe55',
		embedUrl: 'https://app.powerbi.com/reportEmbed',
		tokenType: models.TokenType.Aad,
		accessToken: 'e4...rf',
		settings: {
			extensions: [
		        {
		            command: {
		                name: "command name",
		                title: "command title",
		                icon: "data:image/png;base64,iVBORw0KGgoAAAANSUhEU...AAABJRU5ErkJggg==",
		                extend:
		                {
		                    visualContextMenu: {
		                        title: "context menu title",
		                    },
		                    visualOptionsMenu: {
		                        title: "options menu title",
		                    }
		                }
		            }
		        }
			]
		}
	};
	 
	// Get a reference to the embedded report HTML element
	var embedContainer = document.getElementById('embedContainer');
	 
	// Embed the report and display it within the div container.
	var report = powerbi.embed(embedContainer, embedConfiguration);
	 
	// Report.on will add an event handler to commandTriggered event which prints to console window.
	report.on("commandTriggered", function(command) {
	    console.log(command);
	});
	```

## Valid Base64 icon example

	"data:image/png;base64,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"

