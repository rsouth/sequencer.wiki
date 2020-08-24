

# Font Sizes

Example of CImg rendering a bunch of font sizes.

```C++
CImg<unsigned char> img(1000, 1000, 1, 3);
img.fill(255);
for (int i = 1; i < 30; i++) {
    img.draw_text(10, (25*i), std::string(std::to_string(i) + " Test Message! (TESTing) [ ]").c_str(), RenderingUtils::BLACK, RenderingUtils::WHITE, 1, i);
}
img.display();
```

![](https://i.ibb.co/T86NZ6R/image.png)
