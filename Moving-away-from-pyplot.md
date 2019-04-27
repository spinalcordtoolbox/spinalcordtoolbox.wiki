Matplotlib has two interfaces: pyplot (based on MATLAB) or object-oriented (OO) interface. Pyplot inteface is causing problems with backend on some headless stations. The purpose of this wiki is to explain how to refactor the code to a all OO interface. With this, figures are not displayed to the frontend, but saved. In this case, we utilize an instance of axes.Axes in order to render visualizations on an instance of figure.Figure.

**OO Approach:**
```python
from matplotlib.backends.backend_agg import FigureCanvasAgg as FigureCanvas
from matplotlib.figure import Figure

fig = Figure()
# A canvas must be manually attached to the figure (pyplot would automatically
# do it).  This is done by instantiating the canvas with the figure as
# argument.
FigureCanvas(fig)
ax = fig.add_subplot(111)
ax.plot([1, 2, 3])
ax.set_title('hi mom')
ax.grid(True)
ax.set_xlabel('time')
ax.set_ylabel('volts')
fig.savefig('test')
```


More info:
- https://matplotlib.org/tutorials/introductory/lifecycle.html

