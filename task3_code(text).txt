from PIL import Image, ImageDraw


def turn(a, b, c):
    return (b[0] - a[0]) * (c[1] - a[1]) - (b[1] - a[1]) * (c[0] - a[0])


def build_chain(points):
    chain = []
    for point in points:
        while len(chain) >= 2 and turn(chain[-2], chain[-1], point) <= 0:
            chain.pop()
        chain.append(point)
    return chain


with open("DS8.txt", encoding="utf-8-sig") as dataset:
    points = [tuple(map(int, line.split())) for line in dataset if line.strip()]

ordered = sorted(set(points))
hull = ordered
if len(ordered) > 1:
    lower = build_chain(ordered)
    upper = build_chain(reversed(ordered))
    hull = lower[:-1] + upper[:-1]

with open("DS8_hull.txt", "w", encoding="utf-8") as output:
    for x, y in hull:
        output.write(f"{x} {y}\n")

width, height = 960, 540
image = Image.new("RGB", (width, height), "white")
draw = ImageDraw.Draw(image)
draw.point([(x, height - 1 - y) for x, y in points], fill="black")

outline = [(x, height - 1 - y) for x, y in hull]
if outline:
    draw.line(outline + outline[:1], fill="blue", width=1)

image.save("DS8_hull.png")
