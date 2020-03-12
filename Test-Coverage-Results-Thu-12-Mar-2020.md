```
------------------------------------------------------|---------|----------|---------|---------|------------------------------------------------------------------------------------------------------------
File                                                  | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
------------------------------------------------------|---------|----------|---------|---------|------------------------------------------------------------------------------------------------------------
All files                                             |   80.41 |    66.65 |   77.55 |   80.65 |
 src/actions                                          |    70.9 |     52.1 |   73.36 |   70.73 |
  actionTypes.js                                      |     100 |      100 |     100 |     100 |
  appActions.js                                       |   51.52 |    38.89 |   47.06 |   51.52 | ...107,111,124,126,145,152,165,166,171,172,178,209,221,227,241,242,248,250,251,253,255,256,259,261,268,274
  appConfigActions.js                                 |   39.22 |    11.11 |      50 |   39.22 | ...1,66,67,73,91,92,98,100,101,103,107,108,113,117,123,130,136,137,142,143,149,183,203,209,210,215,216,222
  appSecretActions.js                                 |   39.22 |    11.11 |      50 |   39.22 | ...1,66,67,73,91,92,98,100,101,103,107,108,113,117,123,130,136,137,142,143,149,183,203,209,210,215,216,222
  batchedActions.js                                   |   64.41 |    71.43 |   57.14 |   65.45 | 41,46,48,55,63,105,145,152-154,160,161,169,187,192-194,200,208
  catalogActions.js                                   |   88.24 |    83.33 |   93.33 |   88.24 | 31,90,92,97
  clusterActions.js                                   |   70.15 |    70.21 |   78.05 |   69.23 | ...247-249,251,253,282,288,311,313,321,324,359,367,369,397,401,412,418,479,480,485,487,490,495,498,504,506
  forgotPasswordActions.js                            |     100 |      100 |     100 |     100 |
  invitationActions.js                                |   66.67 |       50 |      70 |   66.67 | 21,22,45,47,54,58,93,95,102,106
  modalActions.js                                     |     100 |      100 |     100 |     100 |
  nodePoolActions.js                                  |   75.41 |    57.14 |   82.61 |   74.14 | 36,38,44,110,116,124,126,163,165,173,175,224,231,239,241
  organizationActions.js                              |   65.35 |    66.67 |   71.43 |   65.08 | ...346,393,394,396,402,436,437,444,454,455,470,471,473,474,476-478,484-486,492,493,496,502,509,513,515,522
  releaseActions.js                                   |   70.59 |    66.67 |     100 |   70.59 | 15,22,27,41,48
  userActions.js                                      |      74 |       60 |   81.58 |      74 | 40,54,59,74,80,198-200,212,215,222,229,233,235,259,261,266,306,308,315,343,345,351,377,379,386
 src/components                                       |   84.21 |      100 |   83.33 |   84.21 |
  Layout.js                                           |   82.35 |      100 |      80 |   82.35 | 55,57,58
  Routes.js                                           |     100 |      100 |     100 |     100 |
 src/components/AccountSettings                       |   95.18 |    76.32 |   95.83 |   95.18 |
  AccountSettings.js                                  |     100 |      100 |     100 |     100 |
  ChangeEmailForm.js                                  |   93.33 |    63.64 |    87.5 |   93.33 | 23,96
  ChangePasswordForm.js                               |   95.83 |    81.48 |     100 |   95.83 | 77,139
 src/components/AppCatalog                            |     100 |      100 |     100 |     100 |
  AppCatalog.js                                       |     100 |      100 |     100 |     100 |
 src/components/AppCatalog/AppDetail                  |    89.3 |     67.9 |   84.38 |   89.67 |
  AppDetail.js                                        |   94.12 |    93.75 |      80 |   94.12 | 15
  ClusterPicker.js                                    |     100 |       50 |     100 |     100 | 54,63,77
  FileInput.js                                        |   89.47 |       50 |      75 |   89.47 | 33,40
  Input.js                                            |   94.74 |    83.33 |    87.5 |   94.74 | 48
  InstallAppForm.js                                   |   92.86 |    64.29 |   85.71 |   92.86 | 51,52
  InstallAppModal.js                                  |   85.09 |    56.52 |   82.14 |   85.71 | 50,51,65,100,103,109,113,117,131,139,151,167,176,214,215,309
 src/components/AppCatalog/AppList                    |   72.86 |    56.25 |   65.22 |   72.06 |
  AppList.js                                          |     100 |       75 |     100 |     100 | 13
  AppListInner.js                                     |   64.44 |       50 |      50 |   63.64 | 20,22,24,25,28,30,35,57,76,84,85,88,90,94,98,100
  AppListItems.js                                     |      80 |       50 |      80 |   78.57 | 54,75,77
  AppListSearch.js                                    |     100 |       50 |     100 |     100 | 9
 src/components/AppCatalog/CatalogList                |      92 |       50 |    87.5 |      92 |
  CatalogExternalLink.js                              |   71.43 |      100 |      50 |   71.43 | 12,15
  CatalogList.js                                      |     100 |       50 |     100 |     100 | 12
  CatalogRepo.js                                      |     100 |      100 |     100 |     100 |
 src/components/Auth                                  |   88.24 |     88.1 |   96.43 |   88.24 |
  AdminLogin.js                                       |     100 |      100 |     100 |     100 |
  Login.js                                            |   96.67 |      100 |   90.91 |   96.67 | 27
  Logout.js                                           |   63.64 |    71.43 |     100 |   63.64 | 20,21,26,27
  OAuthCallback.js                                    |   94.44 |      100 |     100 |   94.44 | 31
  parseErrorMessages.js                               |   63.64 |    78.57 |     100 |   63.64 | 11,17,18,23
 src/components/Cluster                               |     100 |      100 |     100 |     100 |
  Cluster.js                                          |     100 |      100 |     100 |     100 |
 src/components/Cluster/ClusterDetail                 |   71.31 |    61.34 |   67.19 |   71.65 |
  AddNodePool.js                                      |   70.42 |    68.75 |      40 |   71.43 | 195-197,200,201,203,207,210,212-214,220,222,228,235,242,376,381,439,443
  AvailabilityZonesParser.js                          |   65.38 |    21.43 |   57.14 |   66.67 | 53,54,66,69,71,73,75,82
  AvailabilityZonesWrapper.js                         |     100 |      100 |     100 |     100 |
  CertificateOrgsLabel.js                             |      90 |       75 |     100 |      90 | 41
  ClusterApps.js                                      |      86 |    83.87 |   83.33 |   87.76 | 210-212,214,220,221
  ClusterDetail.js                                    |     100 |      100 |     100 |     100 |
  ClusterDetailView.js                                |      70 |       68 |   72.73 |      70 | 82,89,91,98,111,120,121,123,124,138,146,151,156,159,181,182,190,208
  CredentialInfoRow.js                                |   42.86 |    30.77 |     100 |   42.86 | 14,15,25,26,36,37,45,58
  ExpiryHoursPicker.js                                |   36.17 |        0 |   31.58 |   36.17 | 47,53,59,60,66,72,73,79,85,86,92,98,99,105,111,116,122,126,128,130,134,136,139-141,145,151,154,155,158
  KeyPairCreateModal.js                               |    50.6 |    29.63 |   33.33 |    50.6 | ...,48-50,55,56,59,64,72,75,81,84,87,89,90,101,127,131-138,142,151,162,164-166,168,173,177,181,185,325,375
  KeyPairDetailsModal.js                              |      30 |    16.67 |   33.33 |      30 | 12,23,25,28,29,32,47
  KeyPairs.js                                         |   51.35 |    58.33 |   38.46 |   51.35 | 21,25,27,33,34,37,43,44,51,87,93,132,133,135,143,152,161,211
  NodePool.js                                         |   88.57 |       80 |   84.62 |   91.18 | 50,73,75
  NodePoolDropdownMenu.js                             |      80 |      100 |      80 |      80 | 31,32
  NodesRunning.js                                     |     100 |    91.67 |     100 |     100 | 24
  PortMappingsRow.js                                  |     100 |      100 |     100 |     100 |
  RegionAndVersions.js                                |   76.47 |       70 |   85.71 |   78.57 | 23,25,75
  ScaleClusterModal.js                                |   96.25 |    93.55 |   94.12 |   96.25 | 66,151,248
  ScaleNodePoolModal.js                               |   72.73 |    40.91 |   88.89 |   74.39 | 61,113,135,141,177,179,189,197,207,209,210,217,218,225,236,238,239,257,276,333,343
  Tabs.js                                             |     100 |      100 |     100 |     100 |
  URIBlock.js                                         |     100 |      100 |     100 |     100 |
  UpgradeClusterModal.js                              |   27.27 |     6.25 |   21.05 |   27.27 | ...,53-55,58,60,61,63,65,81,82,84,94,95,97,106,107,109,118,127,130,178,204,210,212,217,224,227,238,239,242
  V4ClusterDetailTable.js                             |     100 |    83.33 |     100 |     100 | 42,46
  V5ClusterDetailTable.js                             |   93.44 |    85.71 |   96.43 |   93.22 | 274,414,415,418
  WorkerNodesAWS.js                                   |     100 |     62.5 |     100 |     100 | 23,29,60,71
  WorkerNodesAzure.js                                 |     100 |       60 |     100 |     100 | 39,45,67
  WorkerNodesKVM.js                                   |     100 |       50 |     100 |     100 | 12,16,27
 src/components/Cluster/ClusterDetail/AppDetailsModal |   75.23 |       64 |   76.67 |   75.23 |
  AppDetailsModal.js                                  |   77.61 |    77.78 |   76.47 |   77.61 | 49,62,63,77,80,99-101,111-113,157,164,171,181
  DeleteConfirmFooter.js                              |     100 |      100 |     100 |     100 |
  EditChartVersionPane.js                             |   66.67 |      100 |       0 |   66.67 | 5
  InitialPane.js                                      |     100 |     87.5 |     100 |     100 | 43
  YamlFileUpload.js                                   |   65.63 |       25 |   77.78 |   65.63 | 26,27,37,38,53,59-61,64,69,70
 src/components/Cluster/NewCluster                    |      75 |    64.74 |   60.71 |   75.93 |
  AWSInstanceTypeSelector.js                          |   76.92 |    41.67 |   57.14 |   76.92 | 41,42,50,56,64,71,77,81,113
  AzureVMSizeSelector.js                              |   75.68 |    41.67 |   53.85 |   75.68 | 33,34,42,48,56,63,69,73,105
  ClusterCreationDuration.js                          |     100 |       50 |     100 |     100 | 6,9
  CreateNodePoolsCluster.js                           |   69.89 |    56.76 |   52.94 |      70 | 192,234-236,238,241,242,244,249,251-253,297,312,318,322,323,325,327,333,335,414,419,438,442,494,594
  CreateRegularCluster.js                             |   75.89 |    77.61 |   53.85 |   77.98 | 147,158-160,191,192,234,238,242,259,270,281,294,307,365,370,375,380,385,389,400,494,559,678
  NewCluster.js                                       |   75.68 |    64.71 |   78.57 |   77.78 | 46,47,50,67-69,76,91
  ProviderCredentials.js                              |   53.33 |       40 |     100 |   53.33 | 28-30,39-41,58
  ReleaseSelector.js                                  |     100 |       75 |     100 |     100 | 33,51
  V4AvailabilityZonesSelector.js                      |     100 |      100 |      50 |     100 |
 src/components/ForgotPassword                        |   85.32 |    71.05 |   94.87 |   85.19 |
  ForgotPassword.js                                   |   67.74 |       50 |   90.91 |   67.74 | 47,49,54,56,58,60-62,67,76
  SetPassword.js                                      |   92.31 |    80.77 |   96.43 |   92.21 | 78,83,115,117,195,196
 src/components/GettingStarted                        |   91.78 |       85 |   80.95 |   91.78 |
  CodeBlock.js                                        |   91.89 |    83.33 |   81.82 |   91.89 | 73,100,101
  FileBlock.js                                        |      90 |       80 |      75 |      90 | 53,97,98
  GettingStarted.js                                   |     100 |      100 |     100 |     100 |
  Line.js                                             |     100 |      100 |     100 |     100 |
 src/components/GettingStarted/Steps                  |   55.29 |    35.29 |   41.67 |   56.63 |
  ConfigureKubectl.js                                 |   65.22 |    42.86 |      50 |   68.18 | 23,27,35,73,105,130,136
  ConfigureKubectlAlternative.js                      |    7.69 |        0 |       0 |       8 | 16,29,30,37,43,52,55,57,58,70,71,78,83,88,91,97,104,113,210,214,220,224,327
  NextSteps.js                                        |     100 |      100 |     100 |     100 |
  Overview.js                                         |   85.71 |      100 |      50 |   85.71 | 9
  SimpleExample.js                                    |   78.26 |       50 |   88.89 |   78.26 | 27,31,50,57,65
 src/components/Home                                  |   88.89 |    81.03 |   83.87 |   88.64 |
  ClusterDashboardItem.js                             |   88.46 |       75 |      75 |      88 | 44,73,121
  ClusterDashboardLoadingPlaceholder.js               |     100 |      100 |     100 |     100 |
  ClusterDashboardResources.js                        |     100 |    73.33 |     100 |     100 | 52,57,65,69,73,77
  Home.js                                             |   82.05 |    85.71 |   76.92 |   82.05 | 53,54,58,59,61,62,128
  UpgradeNotice.js                                    |     100 |      100 |     100 |     100 |
 src/components/Modals                                |    90.7 |    89.83 |      88 |    90.7 |
  GenericModal.js                                     |     100 |      100 |     100 |     100 |
  Modals.js                                           |   90.91 |     89.8 |   86.67 |   90.91 | 40,52,118,120,129,131
  ReleaseDetailsModal.js                              |   88.24 |     87.5 |   88.89 |   88.24 | 23,116
 src/components/Organizations                         |     100 |      100 |     100 |     100 |
  Organizations.js                                    |     100 |      100 |     100 |     100 |
 src/components/Organizations/Detail                  |   65.74 |    28.81 |      75 |   65.74 |
  Credentials.js                                      |   69.23 |       50 |   66.67 |   69.23 | 32,42,43,54
  CredentialsDisplay.js                               |   82.35 |    66.67 |     100 |   82.35 | 25,64,99
  CredentialsForm.js                                  |    3.85 |        0 |       0 |    3.85 | 17,29,32,34,42-44,55,57,60,66,68,76-79,81,88-90,94,95,180,181,244
  Detail.js                                           |     100 |      100 |     100 |     100 |
  View.js                                             |   87.18 |       50 |   93.33 |   87.18 | 71,93,94,97,254
 src/components/Organizations/List                    |     100 |      100 |     100 |     100 |
  List.js                                             |     100 |      100 |     100 |     100 |
 src/components/SignUp                                |    95.1 |    83.93 |   95.56 |    95.1 |
  PasswordField.js                                    |     100 |      100 |     100 |     100 |
  SignUp.js                                           |   93.81 |       86 |   93.75 |   93.81 | 41,104,105,273,282,286,290
  StatusMessage.js                                    |     100 |       50 |     100 |     100 | 68,72
  TermsOfService.js                                   |     100 |      100 |     100 |     100 |
 src/components/UI                                    |   80.06 |    65.22 |   64.86 |   81.01 |
  AWSAccountID.js                                     |   33.33 |      100 |       0 |   33.33 | 6,13,15,17
  AppContainer.js                                     |   54.17 |        0 |       0 |   56.52 | 23,24,35,133,135,137,148,150,157,159
  AvailabilityZonesLabel.js                           |      92 |     37.5 |      80 |      92 | 111,112
  AvailabilityZonesLabels.js                          |     100 |      100 |     100 |     100 |
  Button.js                                           |     100 |      100 |     100 |     100 |
  CatalogTypeLabel.js                                 |   90.48 |    83.33 |     100 |   90.48 | 56,57
  ClusterDetailPreinstalledApp.js                     |     100 |      100 |     100 |     100 |
  ClusterEmptyState.js                                |   88.89 |       75 |     100 |   88.89 | 46
  ClusterIDLabel.js                                   |      80 |    83.33 |   71.43 |      80 | 55,56,58,62
  ComponentChangelog.js                               |     100 |      100 |     100 |     100 |
  DropdownMenu.js                                     |   70.59 |        0 |   55.56 |      75 | 68,69,75,79
  EmptyStateDisplay.js                                |      80 |       50 |     100 |      80 | 11
  ErrorFallback.js                                    |      50 |       50 |      50 |   55.56 | 10,22,23,25
  LoadingIndicator.js                                 |     100 |      100 |     100 |     100 |
  LoadingOverlay.js                                   |     100 |      100 |     100 |     100 |
  LoginFormContainer.js                               |     100 |      100 |     100 |     100 |
  NumberPicker.js                                     |   75.61 |    78.95 |    62.5 |   75.61 | 141,142,144,150,151,153,191,206,219,290
  RefreshableLabel.js                                 |      95 |      100 |      80 |   94.44 | 60
  ReleaseComponentLabel.js                            |   86.36 |       50 |     100 |   86.36 | 54,66,68
  StyleGuide.js                                       |   45.45 |      100 |       0 |   45.45 | 27,29,42,44,45,48
  ValidationErrorMessage.js                           |     100 |      100 |     100 |     100 |
  ViewEditName.js                                     |      80 |     62.5 |      75 |   80.95 | 97,101,102,117,123,141,142,148
 src/components/UI/AppDetails                         |   97.67 |    77.27 |   93.75 |   97.67 |
  AppDetails.js                                       |   92.86 |    61.54 |      75 |   92.86 | 147
  AppDetailsBody.js                                   |     100 |      100 |     100 |     100 |
  AppDetailsItem.js                                   |     100 |      100 |     100 |     100 |
  ChartVersionsTable.js                               |     100 |      100 |     100 |     100 |
 src/components/UI/Navigation                         |     100 |      100 |     100 |     100 |
  Navigation.js                                       |     100 |      100 |     100 |     100 |
  OrganizationDropdown.js                             |     100 |      100 |     100 |     100 |
  UserDropdown.js                                     |     100 |      100 |     100 |     100 |
 src/components/UI/OrganizationList                   |     100 |       90 |     100 |     100 |
  OrganizationList.js                                 |     100 |      100 |     100 |     100 |
  OrganizationListRow.js                              |     100 |    83.33 |     100 |     100 | 37
 src/components/UI/VersionPicker                      |   97.06 |       90 |   94.44 |   97.06 |
  VersionPicker.js                                    |   97.06 |       90 |   94.44 |   97.06 | 119
 src/components/Users                                 |   93.08 |    81.82 |   80.49 |   92.97 |
  DeleteUserModal.js                                  |     100 |      100 |     100 |     100 |
  UnexpireUserModal.js                                |     100 |       50 |     100 |     100 | 7
  Users.js                                            |   92.98 |    71.43 |      85 |   92.98 | 45,74,104,143
  UsersLoader.js                                      |     100 |      100 |     100 |     100 |
  UsersModal.js                                       |     100 |      100 |   33.33 |     100 |
  UsersPlaceholder.js                                 |      50 |      100 |       0 |      50 | 4
  UsersTable.js                                       |   93.94 |    84.21 |   81.82 |   93.55 | 33,129
  UsersUtils.js                                       |   89.47 |       80 |     100 |   89.47 | 25,41
 src/components/Users/InviteUserModal                 |   92.06 |    88.46 |   71.43 |    91.8 |
  InviteUserForm.js                                   |    87.5 |      100 |   42.86 |   85.71 | 24
  InviteUserSuccess.js                                |   93.33 |       50 |      80 |   93.33 | 48
  index.js                                            |    92.5 |       95 |   88.89 |   92.31 | 48,94,98
 src/components/shared                                |   79.44 |    58.06 |   72.22 |   79.89 |
  Copyable.js                                         |     100 |      100 |     100 |     100 |
  DocumentTitle.js                                    |     100 |      100 |     100 |     100 |
  EmailField.js                                       |   78.95 |    33.33 |   66.67 |   78.95 | 31-33,46,72,73,90,95
  InputField.js                                       |   77.78 |       50 |   64.29 |   77.78 | 50-52,66,93-95,107,112,117
  NodeCountSelector.js                                |      90 |      100 |      75 |      90 | 24,56
  VirtualizedScrollableGrid.js                        |   72.58 |       50 |   73.33 |   73.77 | 23,65,70,86,96,105,117,119,120,142,152,183,188,190,191,194
 src/images                                           |     100 |      100 |     100 |     100 |
  index.js                                            |     100 |      100 |     100 |     100 |
 src/lib                                              |   81.45 |    56.38 |   84.51 |   81.04 |
  auth0.js                                            |   94.44 |      100 |    87.5 |   94.44 | 42
  flashMessage.js                                     |   94.44 |       75 |      80 |   94.44 | 62
  helpers.js                                          |   46.58 |    30.23 |      50 |   45.07 | ...74,76-78,81,100,102,105,134,135,141,142,145,149,154,155,158-160,162,200-203,205,206,208,212-214,217,225
  pageVisibilityTracker.js                            |   42.86 |       40 |      75 |   42.86 | 8-13,29,51
  passageClient.js                                    |     100 |    83.33 |     100 |     100 | 28
  passwordValidation.js                               |     100 |      100 |     100 |     100 |
  platform.js                                         |   84.62 |       50 |     100 |   83.33 | 39,42
  routePath.js                                        |     100 |      100 |     100 |     100 |
 src/lib/effects                                      |     100 |      100 |     100 |     100 |
  useCopyToClipboard.js                               |     100 |      100 |     100 |     100 |
  useDebounce.js                                      |     100 |      100 |     100 |     100 |
  useDelayedChange.js                                 |     100 |      100 |     100 |     100 |
  useDocumentTitle.js                                 |     100 |      100 |     100 |     100 |
  usePrevious.js                                      |     100 |      100 |     100 |     100 |
 src/model/clients                                    |     100 |      100 |     100 |     100 |
  GenericResponse.js                                  |     100 |      100 |     100 |     100 |
  GiantSwarmClient.js                                 |     100 |      100 |     100 |     100 |
  HttpClient.js                                       |     100 |      100 |     100 |     100 |
  index.js                                            |       0 |        0 |       0 |       0 |
 src/model/services/giantSwarm                        |     100 |      100 |     100 |     100 |
  constants.js                                        |     100 |      100 |     100 |     100 |
  index.js                                            |       0 |        0 |       0 |       0 |
  info.js                                             |     100 |      100 |     100 |     100 |
 src/model/storage                                    |     100 |       50 |     100 |     100 |
  LocalStorage.js                                     |     100 |       50 |     100 |     100 | 20
 src/reducers                                         |   86.52 |       75 |   95.45 |   86.59 |
  catalogReducer.js                                   |   88.24 |       80 |     100 |   88.24 | 25,27
  clusterReducer.js                                   |   78.05 |    62.96 |      75 |      80 | 35,36,39,70-72,75,89
  credentialReducer.js                                |      90 |    66.67 |     100 |      90 | 25
  entityErrorReducer.js                               |      75 |       60 |     100 |   72.73 | 18,20,26
  entityLoadingReducer.js                             |   81.82 |    83.33 |     100 |      80 | 24,29
  errorReducer.js                                     |     100 |      100 |     100 |     100 |
  index.js                                            |     100 |      100 |     100 |     100 |
  invitationReducer.js                                |      90 |    66.67 |     100 |      90 | 21
  loadingReducer.js                                   |     100 |      100 |     100 |     100 |
  mainReducer.js                                      |   86.96 |       80 |     100 |   86.36 | 66,68,76
  modalReducer.js                                     |   93.65 |    94.44 |     100 |   93.65 | 84,85,90,92
  nodePoolReducer.js                                  |   85.71 |    83.33 |     100 |   85.71 | 33,35
  organizationReducer.js                              |   66.67 |       50 |     100 |   66.67 | 29,31,39,41,46,48
  releaseReducer.js                                   |   90.91 |    66.67 |     100 |   90.91 | 27
  userReducer.js                                      |   85.71 |       80 |     100 |   85.71 | 22,24
 src/selectors                                        |   96.25 |     87.5 |     100 |   98.68 |
  authSelectors.js                                    |     100 |      100 |     100 |     100 |
  clusterSelectors.js                                 |   95.31 |    86.11 |     100 |   98.33 | 150
  selectorUtils.js                                    |     100 |      100 |     100 |     100 |
 src/shared                                           |       0 |        0 |       0 |       0 |
  index.js                                            |       0 |        0 |       0 |       0 |
 src/shared/constants                                 |     100 |      100 |     100 |     100 |
  authorizationTypes.js                               |     100 |      100 |     100 |     100 |
  fallbackMessages.js                                 |     100 |      100 |     100 |     100 |
  index.js                                            |     100 |      100 |     100 |     100 |
  providers.js                                        |     100 |      100 |     100 |     100 |
  routes.js                                           |     100 |      100 |     100 |     100 |
  statusCodes.js                                      |     100 |      100 |     100 |     100 |
 src/stores                                           |     100 |      100 |     100 |     100 |
  configureStore.js                                   |     100 |      100 |     100 |     100 |
 src/styles                                           |     100 |      100 |     100 |     100 |
  index.js                                            |     100 |      100 |     100 |     100 |
  theme.js                                            |     100 |      100 |     100 |     100 |
 src/styles/transitions                               |     100 |      100 |     100 |     100 |
  BaseTransition.js                                   |     100 |      100 |     100 |     100 |
  SlideTransition.js                                  |     100 |      100 |     100 |     100 |
 src/utils                                            |   89.74 |    79.31 |     100 |   91.67 |
  clusterUtils.js                                     |   89.66 |    79.63 |     100 |   92.45 | 33,55,70,79
  localStorageUtils.js                                |      90 |       75 |     100 |   89.47 | 16,24
 testUtils                                            |   92.86 |     87.5 |      80 |   92.86 |
  assetsMock.js                                       |     100 |      100 |     100 |     100 |
  renderUtils.js                                      |   92.31 |     87.5 |      80 |   92.31 | 79
 testUtils/mockHttpCalls                              |   97.96 |       60 |    87.5 |   97.92 |
  appCatalogs.js                                      |     100 |      100 |     100 |     100 |
  apps.js                                             |     100 |      100 |     100 |     100 |
  auth.js                                             |     100 |      100 |     100 |     100 |
  catalogIndex.js                                     |     100 |      100 |     100 |     100 |
  clusters.js                                         |     100 |      100 |     100 |     100 |
  constantsAndHelpers.js                              |   95.24 |       60 |    87.5 |      95 | 34
  index.js                                            |       0 |        0 |       0 |       0 |
  info.js                                             |     100 |      100 |     100 |     100 |
  invites.js                                          |     100 |      100 |     100 |     100 |
  nodePools.js                                        |     100 |      100 |     100 |     100 |
  organizations.js                                    |     100 |      100 |     100 |     100 |
  releases.js                                         |     100 |      100 |     100 |     100 |
  status.js                                           |     100 |      100 |     100 |     100 |
  user.js                                             |     100 |      100 |     100 |     100 |
------------------------------------------------------|---------|----------|---------|---------|------------------------------------------------------------------------------------------------------------

Test Suites: 45 passed, 45 total
Tests:       1 skipped, 219 passed, 220 total
Snapshots:   0 total
Time:        90.266s
Ran all test suites.
✨  Done in 92.43s.
```