UNIWatchMate.startDiscovery(
                    12000,
                    WmTimeUnit.MILLISECONDS,
                    WmDeviceModel.SJ_WATCH,
                    "oraimoWatchNeo"
                )?.asFlow()
                    ?.catch {
                        this::class.simpleName?.let { tag ->
                            Timber.e("startDiscovery error ${it.message}")
                        }
                        ToastUtil.showToast(it.message, true)
                    }.onCompletion {
                        this::class.simpleName?.let { tag ->
                            Timber.e("startDiscover onCompletion")
                        }
                        viewBind.refreshLayout.isRefreshing = false
                        startSearch = false
                    }.collect {
                        this::class.simpleName?.let { it1 -> Timber.tag(it1).i(it.toString()) }
                        searchDevicesAdapter.newScanResult(it, WmDeviceModel.SJ_WATCH, "OSW-802N")
                    }