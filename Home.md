# Home page

There are two options for setup homepage:
1. **By default homepage displays 10 latest products** - default WordPress feature, `index.php` is a template:
![Homepage default template](https://github.com/chyvak1831/starter_img/raw/master/homepage01.jpg?raw=true)

2. You can to setup static page as homepage, **Starter has custom template** `templates\page-home.php` specially for that.  
Create page firstly using template 'Home' and then select as static page:
![Homepage custom template](https://github.com/chyvak1831/starter_img/raw/master/homepage02.jpg?raw=true)

    Custom template has two features:   
   1. **Fullwidth-container carousel**.  
   You can to setup desktop only image and it will be used for all screens, but _usually aspect ratio of fullwidth carousel for desktop looks bad on mobile_ (due devices has too different screen aspect ratio) - so optionally you **can to setup different images for tablet/mobile**.  
   _Best aspect ratio_ tip for each device provided.  
   Also optionally you can to _setup link for each slide_.
![Homepage custom template](https://github.com/chyvak1831/starter_img/raw/master/homepage03.jpg?raw=true)
   2. **Product collections.**