`@import '~modules/variables';
@import '~modules/breakpoints';

pie-chart {

    .wrapper {
        height: 450px;
        background: $component-background-color;

        .title {
            text-align: center;
            padding: 26px 0;
            font-size: $font-size-mid;
            font-weight: 400;
        }
    }

    .legend-icon {
        border-radius: 50%;
        border-width: 1px;
        border-style: solid;
        min-width: 15px;
        min-height: 15px;
        display: inline-block;
        margin-right: 7px;
        vertical-align: middle;

        &.cash {
            background-color: rgba($pie-chart-asset-class-asset-cash, $pie-chart-asset-class-legend-fill-opacity);
            border-color: $pie-chart-asset-class-asset-cash;
        }

        &.rohstoffe {
            background-color: rgba($pie-chart-asset-class-asset-commodities, $pie-chart-asset-class-legend-fill-opacity);
            border-color: $pie-chart-asset-class-asset-commodities;
        }

        &.aktien {
            background-color: rgba($pie-chart-asset-class-asset-stock, $pie-chart-asset-class-legend-fill-opacity);
            border-color: $pie-chart-asset-class-asset-stock;
        }

        &.renten {
            background-color: rgba($pie-chart-asset-class-asset-bonds, $pie-chart-asset-class-legend-fill-opacity);
            border-color: $pie-chart-asset-class-asset-bonds;
        }
    }

    .legend-text {
        color: $pie-chart-legend-text-color;
        vertical-align: middle;
    }

    .legend {
        margin-left: 25%;
        padding: 4px 0;
    }

    .nv-slice path {
        stroke: 1px;
        stroke-opacity: $pie-chart-asset-class-slice-stroke-opacity;
        fill-opacity: $pie-chart-asset-class-slice-fill-opacity !important;
    }

    .nvd3.nv-pie path {
        stroke: inherit;
    }
}
`