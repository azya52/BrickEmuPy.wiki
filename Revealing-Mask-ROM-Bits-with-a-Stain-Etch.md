# Disclaimer

I am by no means a professional chemist; the entire process described below was developed by trial and error. Although all the chemicals I use are freely available in stores, this does not mean they are safe. If you choose to replicate the process described below, please observe at least basic safety precautions — ensure good ventilation and wear gloves. Research the hazards associated with hydrofluoric acid and hydrogen peroxide. In any case, proceed at your own risk.

# Materials

For etching, I use "Ф-64," a Russian aluminum soldering flux. I have also found that a similar flux from China (https://www.aliexpress.com/item/1005012825913596.html) works the same way.

For staining, I use the same flux mixed with 12% hydrogen peroxide in a 1:6 flux-to-peroxide ratio. Tests using 6% hydrogen peroxide also yielded positive results.

# The staining process

I clean the die and apply a drop of flux, making sure it covers the entire surface and stays in place due to surface tension. I periodically monitor the etching process under a microscope. First, the metallization layer is removed, followed by the polysilicon, leaving the bare silicon exposed. The process is carried out at room temperature and can take anywhere from 2 to 6 hours, depending on the chip. It's crucial to catch the exact moment when the polysilicon is removed. Since the flux also etches silicon, leaving it on for too long will prevent the staining process from working properly. Next, I thoroughly clean the die to remove any remaining flux. Often, even at this stage, it's possible to see the bits on some chips, although the contrast is usually poor.

The next step is to apply a drop of the flux-and-peroxide mixture. The staining process can happen very quickly, sometimes in as little as tens of seconds, while with other chips it may take minutes or even hours  (I suspect this may depend on how much of the silicon was etched away by the flux during the first stage). It's therefore crucial to monitor the process continuously under a microscope and wash off the mixture as soon as the bits become visible. If the staining isn't sufficient, the process can be repeated.

The main drawback of this method is that the flux etches silicon, while the metallization and polysilicon layers are removed unevenly. This damages the ion-implanted layer, often resulting in uneven staining: some areas may end up overstained, while others remain understained. For this reason, I often perform the staining in two or three stages, taking photographs of the ROM after each one.