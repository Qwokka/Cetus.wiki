## Cetus 101

For this tutorial we will be using the following demo WebAssembly game:

https://wasm.bootcss.com/demo/Tanks/

### Opening Cetus

1. Open the dev console using your browser's keyboard shortcut (**CTRL+SHIFT+I** in Chrome, **CTRL+SHIFT+K** in Firefox)
2. Press the "double arrow" button **>>** and then select **Cetus** from the list of options

### Finding Our Tank's Health

The tanks in this game store health as **f32** (Float 32) values starting at 100. We start by searching for this value.

![cetus_tutorial1](https://user-images.githubusercontent.com/7696485/62917933-0710fd80-bd53-11e9-83ba-7cf9bb9fa6da.png)

There are three important values to our search:

1. The value we are searching for (100)
2. The search comparison (Eq meaning "equal")
3. The memory type to search (f32)

When this search completes, you will likely get 100+ results. We now want to narrow this down by taking our blue tank and damaging (But not killing!) our red tank.

Once we have done this, we want to search for all values from our previous search that are now **less than** 100.

![cetus_tutorial2](https://user-images.githubusercontent.com/7696485/62918131-9cac8d00-bd53-11e9-8d5d-324af9f9197e.png)

Notice we have changed the search comparison to **Lt** (less than).

If we've done things correctly, we should get 2 results. We next want to "bookmark" the first result with the button to the right of the result.

![cetus_tutorial3](https://user-images.githubusercontent.com/7696485/62918239-e7c6a000-bd53-11e9-9c2f-0b83a033fbd5.png)

### Manipulating Our Tank's Health

Now that we've found our tank's health, the first thing we want to do is "freeze" it.

First we navigate to the **bookmark** tab.

![cetus_tutorial4](https://user-images.githubusercontent.com/7696485/62918355-3f650b80-bd54-11e9-88e2-a31caef341e8.png)

We see our bookmark we just added and a few options to manipulate it. Check the box that says "Freeze". Now attempt to damage that same tank again. You should notice that the tank is now invincible.
