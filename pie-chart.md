`import { Funds } from 'models/funds';
import { IEnvConfig }  from 'models/config/environment-config';
import * as d3 from 'd3';

class PieChartController {
    public displayInfoOverlay: boolean;
    private assetClassColors: any;
    private assetClasses: any = ["CASH",  "RENTEN", "AKTIEN", "ROHSTOFFE"];
    private funds: Funds[];
    public api: any;
    private chartOptions: any[];
    private chartData: any[];
    private translate: ng.translate.ITranslateService;

    static $inject = ["$translate", "ENV", "$timeout"];

    constructor(private $translate: ng.translate.ITranslateService, private ENV: IEnvConfig, private $timeout: ng.ITimeoutService) {
        this.assetClassColors = {
            'CASH': this.ENV.instance.colors.assetCash,
            'RENTEN': this.ENV.instance.colors.assetBonds,
            'AKTIEN': this.ENV.instance.colors.assetStock,
            'ROHSTOFFE': this.ENV.instance.colors.assetCommodities
        };
        this.translate = $translate;
    }

    $onChanges(changeObj: any) {

        if (!changeObj.funds.currentValue) {
            return;
        }

        this.funds = changeObj.funds.currentValue;
        this.chartData = this.prepareChartData();
        this.chartOptions = this.getDefaultChartOptions();

        this.$timeout(() => {
            if (this.api) {
                this.api.refresh();
            }
        }, 1000);
    }

    private prepareChartData(): any[] {
        let chartEntries: any[] = [];
        let aggregateAssetClasses: any = this.aggregateAssetClasses();
        for (let assetClass of this.assetClasses) {
            chartEntries.push({
                key: d3.format('.2%')(Number(aggregateAssetClasses[assetClass]) / 100) + ' ' + this.translate.instant("PORTFOLIO_ALLOCATION_".concat(assetClass)),
                value: aggregateAssetClasses[assetClass],
                color: this.assetClassColors[assetClass],
                class: assetClass
            });
        }
        return chartEntries;
    }

    private aggregateAssetClasses(): any[] {
        let result = [];
        for (let assetClass of this.assetClasses) {
            result[assetClass] = Number(0);
        }
        for (let funds of this.funds) {
            result[funds.assetClass] += Number(funds.sharePercentage);
        }
        return result;
    }


    getDefaultChartOptions(): any {
        return {
            chart: {
                type: 'pieChart',
                pie: {
                    id: 'Anlageaufteilung',
                    margin: {
                        top: 0,
                        right: 0,
                        bottom: 0,
                        left: 0
                    }
                },
                donut: true,
                donutRatio: 0.96,
                height: 230,
                // width: '60%',
                x: (d) => { return d.key; },
                y: (d) => { return d.value; },
                showLabels: false,
                showLegend: false,
                legendPosition: 'top',
                duration: 500,
                growOnHover: false,
                tooltip: {
                    enabled: false,
                }
            }
        };
    }

}

export const PieChartComponent: angular.IComponentOptions = {
    template: componentTemplate,
    controller: PieChartController,
    bindings: {
        funds: '<',
        displayInfoOverlay: '<'
    }
};
`