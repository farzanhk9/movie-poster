#!/usr/bin/env python3
# File: movie_poster_generator.py
# A Python CLI that generates personalized movie posters

import argparse
from PIL import Image, ImageDraw, ImageFont, ImageFilter
import random
import os

# -------------------------- Helper Functions --------------------------

def load_font(path, size):
    """Load the specified font with a fallback option."""
    try:
        return ImageFont.truetype(path, size)
    except IOError:
        print(f"Warning: Custom font {path} not found. Falling back to default.")
        return ImageFont.load_default()

def generate_random_color() -> tuple:
    """Generate a random color."""
    return tuple(random.randint(50, 255) for _ in range(3))

def add_text(draw, text, font, color, position, max_width):
    """Add wrapped text to the image."""
    lines = wrap_text(draw, text, font, max_width)
    y = position[1]
    for line in lines:
        width, height = draw.textsize(line, font)
        x = (max_width - width) // 2 + position[0]
        draw.text((x, y), line, font=font, fill=color)
        y += height

def wrap_text(draw, text, font, max_width):
    """Wrap the text to fit within the width of the image."""
    words = text.split()
    lines = []
    line = ""
    for word in words:
        test_line = f"{line} {word}".strip()
        width, _ = draw.textsize(test_line, font)
        if width <= max_width:
            line = test_line
        else:
            if line:
                lines.append(line)
            line = word
    if line:
        lines.append(line)
    return lines

def apply_cinematic_filter(image: Image.Image) -> Image.Image:
    """Apply a cinematic blur to the image for a more dramatic effect."""
    return image.filter(ImageFilter.GaussianBlur(4))

def add_vignette(image: Image.Image) -> Image.Image:
    """Add a vignette effect (dark edges) to the image."""
    width, height = image.size
    gradient = Image.new("L", (width, height), 0)
    draw = ImageDraw.Draw(gradient)
    draw.ellipse((0, 0, width, height), fill=255)
    gradient = gradient.filter(ImageFilter.GaussianBlur(100))
    image.putalpha(gradient)
    return image

def add_title_and_tagline(image: Image.Image, title: str, tagline: str) -> Image.Image:
    """Add the movie title and tagline to the image."""
    width, height = image.size
    draw = ImageDraw.Draw(image)
    font_title = load_font("./fonts/arial.ttf", 100)
    font_tagline = load_font("./fonts/arial.ttf", 30)

    # Add the title
    title_color = generate_random_color()
    add_text(draw, title, font_title, title_color, (0, 0), width)

    # Add the tagline
    tagline_color = generate_random_color()
    add_text(draw, tagline, font_tagline, tagline_color, (0, height // 2), width)

    return image

def add_credits(image: Image.Image, credits: str) -> Image.Image:
    """Add the credits to the bottom of the poster."""
    width, height = image.size
    draw = ImageDraw.Draw(image)
    font_credits = load_font("./fonts/arial.ttf", 20)
    credits_color = generate_random_color()
    add_text(draw, credits, font_credits, credits_color, (0, height - 100), width)
    return image

# -------------------------- Main Function --------------------------

def main():
    # Set up the CLI parser
    parser = argparse.ArgumentParser(description="Generate a personalized movie poster.")
    parser.add_argument("--background", required=True, help="Path to the background image.")
    parser.add_argument("--title", required=True, help="The movie title.")
    parser.add_argument("--tagline", required=True, help="The movie tagline.")
    parser.add_argument("--credits", required=True, help="Credits (e.g., Director, Producer).")
    parser.add_argument("--output", required=True, help="Output file name for the poster.")
    args = parser.parse_args()

    # Load the background image
    if not os.path.exists(args.background):
        print("Error: Background image not found!")
        return
    background = Image.open(args.background)

    # Apply cinematic filter and vignette
    background = apply_cinematic_filter(background)
    background = add_vignette(background)

    # Add the title and tagline
    background = add_title_and_tagline(background, args.title, args.tagline)

    # Add credits
    background = add_credits(background, args.credits)

    # Save the final image
    background.save(args.output)
    print(f"Poster saved as {args.output}")

if __name__ == "__main__":
    main()
