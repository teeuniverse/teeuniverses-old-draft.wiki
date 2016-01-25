ModAPI can help your mod to display sprites in the world. This is done in two steps: create a .mod file downloaded by clients, containing sprite sheet and a list of sprites, and send an NetObject to clients during the game. In this tutorial, we show how to achieved these two steps.

## Add sprites in the .mod file

The .mod file is automatically created when the server start. Its content is defined in the function `CMod_Server::CreateModFile()`, in `src/mod/server.cpp`:

    int CMod_Server::CreateEditorFile(IStorage* pStorage, const char* pFilename)
    {
    	CModAPI_EditorRessourcesCreator Creator("target");
    	
    	//Add some custom elements here
    	
    	if(Creator.Save(pStorage, pFilename) < 0) return false;
    	else return true;
    }

In our case, we want to add a new sprite sheet and a sprite. This can be done by add two lines in the `CMod_Server::CreateModFile` function:

    int CMod_Server::CreateEditorFile(IStorage* pStorage, const char* pFilename)
    {
    	CModAPI_EditorRessourcesCreator Creator("target");
    	
    	int MySprretSheetID = ModCreator.AddImage(pStorage, "./mod/myspreetsheet.png");
    	ModCreator.AddSpriteExternal(MySprretSheetID, 0, 0, 1, 1, 16, 16);

        if(Creator.Save(pStorage, pFilename) < 0) return false;
    	else return true;
    }

The first line, `ModCreator.AddImage(pStorage, "./mod/myspreetsheet.png");` add an image in the .mod file. An ID is automatically associated to this image, based on the number of image in the .mod file. Since `"./mod/myspreetsheet.png"` is the first image, its ID is 0. To make the code more readable, we store this ID in `MySprretSheetID`.
The second line describes a sprite. The first parameter represents the image used to display the sprite.
In this example, we assume that this image is made of 16 x 16 cells (the size of the image doesn't matter). Knowing this, we can declare our sprite using 6 more parameters: the position of the sprite in number of cells, the size of the sprite in number of cells and the number of cells of the image. In this example, the first cell of the image will be use to draw out sprite.