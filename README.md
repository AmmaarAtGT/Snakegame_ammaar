# Snakegame_ammaar
import matplotlib.pyplot as plt
import matplotlib.animation as animation
import random


fig, ax = plt.subplots()
ax.set_xlim(0, 10)
ax.set_ylim(0, 10)
ax.set_title("Catch the Target")
ax.set_xticks([])
ax.set_yticks([])

score = 0


x = random.uniform(1, 9)
y = random.uniform(1, 9)

target = plt.Circle((x, y), 0.3, color='red')
ax.add_patch(target)

score_text = ax.text(0.5, 10.2, "Score: 0", fontsize=12)


def move_target(frame):
    global x, y
    x = random.uniform(1, 9)
    y = random.uniform(1, 9)
    target.center = (x, y)
    return target,


def onclick(event):
    global score

    if event.xdata is None or event.ydata is None:
        return

    distance = ((event.xdata - x) ** 2 + (event.ydata - y) ** 2) ** 0.5

    if distance < 0.3:
        score += 1
        score_text.set_text(f"Score: {score}")
        print("Hit! Score:", score)


fig.canvas.mpl_connect('button_press_event', onclick)

ani = animation.FuncAnimation(
    fig,
    move_target,
    interval=1000,
    blit=False,
    cache_frame_data=False
)

plt.show()