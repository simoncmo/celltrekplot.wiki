# Standard CellTrek workflow to generate relevant figures 

## Step1 : Define Objects (snRNA, ST, and CellTrek) to use
- Select objects
``` R
sn_use  = sn_akimale
ST_use  = ST_akimale
celltrek_use = celltrek_list[[sample]]
graph_use = graph_list[[sample]]
obj_use = plt_info_akimale
```

## Step2 : Define which cell type to target, and Generate plot obj
``` R
sample = '20210129-AKI3M'
cell_type_plt = 'Immune'
km_use = 3
palette_use_cluster = MakeClusterPalette(k = km_use, celltype = cell_type_plt)

#### Make PLOT OBJ
plt_info_akimale = PrepareSpatialPlotObject(celltrek_use, 
                                            graph_use,
                                            km_use = km_use,
                                            palette_cluster = palette_use_cluster,
                                            cell_column = cell_column,
                                            palette = col_cell_type, celltype_highlight = cell_type_plt, n_order = 1)
```

## Step 3 Make ST and snRNA Dimplot
- ST + snPLOT
``` R
p_sn_dim = DimPlot(sn_use, group.by = 'cell_type_Abbr', label = T) + 
    scale_color_manual(values = obj_use$Palettes$palette_celltype) + theme(aspect.ratio = 1)
SpatialDimPlot(ST_use, group.by = 'seurat_clusters')|p_sn_dim
SpatialDimPlot(ST_use, group.by = 'seurat_clusters', alpha = 0) + NoLegend()|SpatialDimPlot(ST_use, group.by = 'seurat_clusters')
``` 
## Step 4: CellTrek Overall
- CellTrek: OVERALL

``` R
p_allpt = MakeDelaunayGraphPlot(obj_use, show_all_points = T)
p_allpt_noedge = MakeDelaunayGraphPlot(obj_use, show_all_points = T, show_edge = F)
p_allpt_noedge|p_allpt
```

## Step 5: CellTrek Neighborhood Spatial Distribution
- Delaunry with neighbor
- Make Delauney Plots - Show Neighbor
```R
options(repr.plot.width = 20, repr.plot.height = 10) # used in Jupyter notebook
p0 = MakeDelaunayGraphPlot(obj_use) 
p1 = p0 %>% AddClusterHighlight(obj_use)
(p0|p1)
```
## Step 6: CellTrek Neighborhood Profile
## Make Delauney And Profile Plot
``` R
options(repr.plot.width = 20, repr.plot.height = 10)
p0 = MakeDelaunayGraphPlot(obj_use) 
p1 = p0 %>% AddClusterHighlight(obj_use, stroke = 0.8, pt_size = 3)
MakeNeighborProfilePlotV2(plot_info_obj = obj_use)| p1
```
## Step 7: Heatmap