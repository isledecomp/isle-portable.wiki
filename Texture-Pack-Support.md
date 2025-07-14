**isle-portable** supports custom texture packs via its built-in texture loader, making it easy to enhance the visuals of *LEGO Island* with high-res textures.

## How to Use a Texture Pack

1. Extract the texture pack (e.g., [lego-island-hd-textures-part1.zip](https://github.com/user-attachments/files/21166509/lego-island-hd-textures-part1.zip), 
[lego-island-hd-textures-part2.zip](https://github.com/user-attachments/files/21201927/lego-island-hd-textures-part2.zip), and 
[lego-island-hd-textures-part3.zip](https://github.com/user-attachments/files/21207676/lego-island-hd-textures-part3.zip)

) and place the `textures` folder in your `diskpath` directory.  
2. Enable the texture loader by adding the following to your `isle.ini` file:

    ```ini
    [extensions]
    texture loader = "true"
    ```

Once set up, the game will use the textures from the `textures` folder in place of the original ones.

## Format and Feature Support

The texture loader supports:  
- **BMP** format  
- **8-bit**, **24-bit**, and **32-bit** color depth  
- **Alpha transparency**  
- **RLE compression**

This allows for detailed and flexible texture replacements with proper transparency and efficient loading.

Here is a full list of the names of textures that the game uses: 
[texture-names.txt](https://github.com/user-attachments/files/21167027/texture-names.txt)

## Example Screenshots
[![Road and Cliffs Preview](https://github.com/user-attachments/assets/85f2824d-086d-4923-b4ca-4e44c8883fd5)](https://github.com/user-attachments/assets/85f2824d-086d-4923-b4ca-4e44c8883fd5)

[![Infomaniac Shirt Preview](https://github.com/user-attachments/assets/13278850-27f8-49c0-af73-05c6e41b6301)](https://github.com/user-attachments/assets/13278850-27f8-49c0-af73-05c6e41b6301)
