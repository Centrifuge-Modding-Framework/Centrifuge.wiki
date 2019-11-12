Manifests are your only way of telling Centrifuge that your mod exists. Below you will learn everything about what a manifest consists of and how to use it to your advantage.  

## Mandatory Manifest Parameters
> ### `FriendlyName` : `string`
> This parameter allows you to provide a human-readable, short name for your mod. It's useful for mod management utilities, this parameter is mandatory.

> ### `ModuleFileName` : `string`
> Your mod's DLL file name. Usually the same as project name + `.dll` at the end.

## Optional Manifest Parameters
> ### `Author` : `string`
> *Defaults to `string.Empty`.*
>
> Specifies the author. Creator of the mod. That means you. This parameter is optional.

> ### `Contact`
> Allows you to provide your Discord username with discriminator, or an e-mail address, for example. Anything that can be used to contact you in case someone wants to contact you regarding the mod.

