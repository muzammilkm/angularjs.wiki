`function post(url, data, successCallBack, errorCallback) {`
            `$http.post(url, data)`
                `.success(function (result) {`
                    `successCallBack(result);`
                `}).error(function (error, data) {`
                    `errorCallback(error, data);`
                `});`
        `}`

`function get(url, data, successCallBack, errorCallback) {`
            `var param = {`
                `params: {`
                    `"matterId": matterId`
                `}`
            `};`
            `$http.get(url, param)`
                `.success(function (result) {`
                    `successCallBack(result);`
                `}).error(function (error, data) {`
                    `errorCallback(error, data);`
                `});`
        `}`