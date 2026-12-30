# Milk strip colour explorer

A browser experiment that turns image colours or manually entered RGB values into a weighted score. Open [index.html](index.html) and select **Start Detection System** to reach [detect.html](detect.html).

## Try a controlled example

Enter 100 for each channel. The score is 100 / 255, about 0.39. Increase each value to 200 and it becomes 0.78. Changing brightness alone can change the category.

The formula uses 40% red, 30% green and 30% blue. The pH display is a formula based on colour differences. Neither output measures microbial load or establishes that milk is safe to drink. Use synthetic examples only. The browser stores the latest result locally.
