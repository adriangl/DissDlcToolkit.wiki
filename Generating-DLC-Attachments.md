This is the user interface for the DLC attachments tab:

![yNQpsbS](https://github.com/adriangl/DissDlcToolkit/assets/1565021/0c86b77e-0f56-4fab-add1-7ebe1e4745af)

This tab has two sections: `Creation` and `Linking`. Let's explain what each of them does:

* The `Creation` tab let us create new DLC Attachments given a DLC Attachment base (the original attachment that you're using to create your custom attachment) so it can retain the same physics data as the original, the DLC slot, and the GMO that you want to use for it. 
This will generate the DLC files in the "dlc" folder next to the program executable.
* The `Linking` tab can link any player/assist controller with an existing attachment controller or an attachment ID. Just select your base player/assist controller and an attachment controller or ID (in big-endian format, as the DLC reporter tab reports them) and click "Link!".
This will overwrite the file that you loaded, as well as keeping a backup of that same file in the same folder where the original .exex file was located. Simple, huh?