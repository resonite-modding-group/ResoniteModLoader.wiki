Add localization support to your mod. [ExampleMod](https://github.com/resonite-modding-group/ExampleMod) provides all of the following structure already set up for usage.

Add a folder called `Locale` next to your mod .csproj file.
```
/ExampleMod/
|   .editorconfig
|   ExampleMod.cs
│   ExampleMod.csproj   
├───/Locale
|       en.json
|       <Add more locale files here>
└───/Properties
        AssemblyInfo.cs
```

Then inside the Locale folder, create `en.json`, additional languages 
```json5
{
	"localeCode": "en",
	"authors": ["ExampleAuthorName"],
	"messages": {
		"ExampleMod.ExampleLocaleKey": "Example Locale Key", //Example key used later
		"Dummy": "Dummy"
	}
}
```

In your .csproj add
```csproj
<ItemGroup>
	<EmbeddedResource Include="Locale\*.json" />
</ItemGroup>
```

To use a locale string, use the name of the key and then call `.AsLocaleKey()`
```cs
var text = "ExampleMod.ExampleLocaleKey".AsLocaleKey();
```