import * as moment from 'moment';

import Simulation from 'models/simulation';

class D3Value {
    x: Date;
    y: number;
    y0?: number;
    darken?: boolean;
    invert?: boolean;
}

export default class SimulationResultMapper {

    constructor(private simulation: Simulation) {
    }


    public toNVD3Model() {
        const yearMonthValues = this.simulation.values.map((v) => v.yearMonth ? moment(v.yearMonth).toDate() : new Date());

        const totalCapital = [];
        for (let i = 0; i <= 4; i++) {
            totalCapital[i] = this.simulation.values.map((v) => v.percentiles[i]);
        }

        const lowestReturn : D3Value[] = [];
        const expectedReturn: D3Value[] = [];
        const expectedReturnLine: D3Value[] = [];
        const highestReturn: D3Value[] = [];

        const eingezahlt = this.simulation.values.map((v) => {
            return {
                x: v.yearMonth ? moment(v.yearMonth).toDate() : new Date(),
                y: v.investedValue as number,
            };
        });

        yearMonthValues.forEach((month, index) => {

            highestReturn.push({
                x: month ? moment(month).toDate() : new Date(),
                y: totalCapital[3][index],
                y0: totalCapital[2][index],
                invert: false,
                darken: false,
            });

            expectedReturn.push({
                x: month ? moment(month).toDate() : new Date(),
                y: totalCapital[2][index],
                y0: totalCapital[1][index],
                invert: true,
                darken: true,
            });

            lowestReturn.push({
                x: month ? moment(month).toDate() : new Date(),
                y: totalCapital[1][index],
                y0: totalCapital[0][index],
                invert: true,
                darken: false,
            });

            expectedReturnLine.push({
                x: month ? moment(month).toDate() : new Date(),
                y: totalCapital[4][index]
            });

        }); // for all year-month values

        /* Line charts data: array of series objects */
        const graphsToBeDisplayed = [
            {
                values: highestReturn,
                key: 'Bestmögliche Entwicklung',
                isArea: true,
                highlight: false,
                invert: false,
                darken: false,
                classed: 'highest-return-range'
            },
            {
                values: expectedReturn,
                key: 'Voraussichtliche Entwicklung',
                isArea: true,
                highlight: false,
                invert: true,
                darken: true,
                classed: 'expected-return-range'
            },
            {
                values: lowestReturn,
                key: 'Entwicklung im ungünstigsten Fall',
                isArea: true,
                highlight: false,
                invert: true,
                darken: false,
                classed: 'lowest-return-range'
            },
            {
                values: eingezahlt,
                key: 'Eingezahlter Betrag',
                isArea: false,
                highlight: false,
                invert: false,
                darken: false,
                classed: 'invested-amount'
            },
            {
                values: expectedReturnLine,
                key: 'Erwartete Entwicklung',
                isArea: false,
                highlight: true,
                invert: false,
                darken: false,
                classed: 'expected-return'
            }
        ];

        return {
            graphsToBeDisplayed: graphsToBeDisplayed,
            yearMonthValues: yearMonthValues,
            feasibility: this.simulation.feasibility.feasibility,
            targetAmount: this.simulation.feasibility.targetAmount,
        };
    }

}
