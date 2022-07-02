## Edge based plot
- Refer to standard workflow to get the `plot_obj`
### 1. Color Edge by cell type
- `EdgePlotByCell` in `/Graph/function_CellTrek_graph_edge.r`
```R
## Demo
# All Cells
pp0=EdgePlotByCell(plot_obj_snonly, color_edge_by = 'cell1', plt_title = 'Color All Edges by First Cell')|
    EdgePlotByCell(plot_obj_snonly, color_edge_by = 'cell2', plt_title = 'Color All Edges by 2nd Cell') + NoLegend()

# Highlight the neighborhood of target cells only
pp1=EdgePlotByCell(plot_obj_snonly, color_edge_by = 'cell1', highlight_neighbor=T, plt_title = 'Color Neighbor Edges by First Cell')|
    EdgePlotByCell(plot_obj_snonly, color_edge_by = 'cell2', highlight_neighbor=T, plt_title = 'Color Neighbor Edges by 2nd Cell')+ NoLegend()

pp0 + plot_layout(guides = 'collect')
pp1 + plot_layout(guides = 'collect')

```
- All Cells

![image](https://user-images.githubusercontent.com/54045654/176988571-d287f5ab-4f3e-4cc6-a40c-4f09f76d3122.png)

- Highlight the neighborhood of target cells only

![image](https://user-images.githubusercontent.com/54045654/176988580-6fa54c3b-aad6-46be-9f60-7411730e2d54.png)
