<table>
<tr><td>                      <b>Name</b>                      </td><td>      <b>Type</b>       </td><td><b>Description</b></td></tr>
<tr><td><code>AddBeam</code> [<code>width</code> width] [<code>texture</code> path] [<code>lifetime</code> ticks]
                                                               </td><td>Sim command             </td><td>Add a test beam into the world. First call sets start position at cursor, second call creates the beam using any parameters passed. Defaults to width of 1.0, lifetime of 10.0, no texture. Uses particle texture of <code>/textures/particles/beam_white_01.dds</code></td></tr>
<tr><td><code>AddImpulse</code> x y z                          </td><td>Sim command             </td><td>Add an impulse in the given direction on the selected units</td></tr>
<tr><td><code>AddLightParticle</code> [<code>lifetime</code> ticks] [<code>size</code> size] [<code>texure</code> path]
                                                               </td><td>Sim command             </td><td>Add a light to the world under the cursor. Defaults to width of 1.0, lifetime of 2.0, no texture.</td></tr>
<tr><td><code>AddSplat</code> [<code>texture</code> path]      </td><td>Console command         </td><td>Add a splat to the world underneath the cursor. Defaults to texture of <code>/env/common/splats/tank_treads_albedo.dds</code></td></tr>
<tr><td><code>AI_DebugArmyIndex</code>                         </td><td>Sim integer variable    </td><td>Set up a army index for debugging purposes. If <code>AI_RenderDebugAttackVectors</code> is true, renders attack vectors for the army's brain</td></tr>
<tr><td><code>AI_DebugCollision</code>                         </td><td>Sim boolean variable    </td><td>Toggle on/off collision detection (likely crashes)</td></tr>
<tr><td><code>AI_DebugIgnorePlayableRect</code>                </td><td>Sim boolean variable    </td><td>Toggle on/off ignore playable rect (likely unused)</td></tr>
<tr><td><code>ai_FreeBuild</code>                              </td><td>Sim boolean variable    </td><td>Unit build costs are 0</td></tr>
<tr><td><code>ai_InitialEnergyCurrency</code>                  </td><td>Console float variable  </td><td>Initial currency of energy economy.</td></tr>
<tr><td><code>ai_InitialEnergyCurrencyMax</code>               </td><td>Console float variable  </td><td>Initial currency of energy storage.</td></tr>
<tr><td><code>ai_InitialMassCurrency</code>                    </td><td>Console float variable  </td><td>Initial currency of mass economy.</td></tr>
<tr><td><code>ai_InitialMassCurrencyMax</code>                 </td><td>Console float variable  </td><td>Initial currency of mass storage.</td></tr>
<tr><td><code>ai_InstaBuild</code>                             </td><td>Sim boolean variable    </td><td>Units build instantly.</td></tr>
<tr><td><code>AI_RenderBombDropZone</code>                     </td><td>Sim boolean variable    </td><td>Toggle on/off rendering of bomb drop zone</td></tr>
<tr><td><code>AI_RenderDebugAttackVectors</code>               </td><td>Sim boolean variable    </td><td>Toggle on/off rendering of debug base attack vectors</td></tr>
<tr><td><code>AI_RenderDebugPlayableRect</code>                </td><td>Sim boolean variable    </td><td>Toggle on/off rendering of debug playable rect</td></tr>
<tr><td><code>AI_RunOpponentAI</code>                          </td><td>Sim boolean variable    </td><td>Set the return value of <code>IsOpponentAIRunning</code> Lua functions</td></tr>
<tr><td><code>ai_SteeringAirTolerance</code> num               </td><td>Sim float variable      </td><td>Tolerance used to detect whether an aircraft has reached its destination. Defaults to 4.0</td></tr>
<tr><td><code>AirLookAheadMult</code> num                      </td><td>Sim float variable      </td><td>Alter the air units look ahead distance multiplier for terrain height. Defaults to 1.0</td></tr>
<tr><td><code>ANI_DumpSkeleton</code>                          </td><td>Console command         </td><td>Dump the skeleton for the selected entity</td></tr>
<tr><td><code>BeginLoggingStats</code> file                    </td><td>Console command         </td><td>Begin logging stats</td></tr>
<tr><td><code>BlingBling</code>                                </td><td>Console command         </td><td>Cash money yo</td></tr>
<tr><td><code>cam_DefaultLOD</code>                            </td><td>Console float variable  </td><td>default value for camera level-of-detail scaling factor</td></tr>
<tr><td><code>cam_DefaultMiniLOD</code>                        </td><td>Console float variable  </td><td>Default LOD for mini-map</td></tr>
<tr><td><code>cam_EntityBoxExpand</code>                       </td><td>Console float variable  </td><td>How much to expand the entity box when targetting entity</td></tr>
<tr><td><code>cam_FarFOV</code>                                </td><td>Console float variable  </td><td>FOV to use for perspective camera at farthest zoom, in degrees</td></tr>
<tr><td><code>cam_FarPitch</code>                              </td><td>Console float variable  </td><td>Pitch of camera at farthest zoom, in degrees</td></tr>
<tr><td><code>cam_Free</code>                                  </td><td>Console boolean variable</td><td>Allow the camera to remain rotated</td></tr>
<tr><td><code>cam_HighLOD</code>                               </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>cam_LowLOD</code>                                </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>cam_MediumLOD</code>                             </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>cam_MinSpinPitch</code>                          </td><td>Console float variable  </td><td>The min pitch resulting from a spin</td></tr>
<tr><td><code>cam_NearFOV</code>                               </td><td>Console float variable  </td><td>FOV to use for perspective camera at nearest zoom, in degrees</td></tr>
<tr><td><code>cam_NearPitch</code>                             </td><td>Console float variable  </td><td>Pitch of camera at nearest zoom, in degrees</td></tr>
<tr><td><code>cam_NearZoom</code>                              </td><td>Console float variable  </td><td>Closest mouse can zoom in to terrain</td></tr>
<tr><td><code>cam_PanSpeed</code>                              </td><td>Console float variable  </td><td>How fast the camera pans.</td></tr>
<tr><td><code>cam_SetLOD</code>                                </td><td>Console float variable  </td><td>Set the lod scale factor for a camera</td></tr>
<tr><td><code>cam_ShakeMult</code>                             </td><td>Console float variable  </td><td>How much camera shake to allow.</td></tr>
<tr><td><code>cam_SpinSpeed</code>                             </td><td>Console float variable  </td><td>How fast mouse spins camera, in degrees across screen size</td></tr>
<tr><td><code>cam_TrackProjectileTimeout</code>                </td><td>Console float variable  </td><td>Delay after tracking a projectile.</td></tr>
<tr><td><code>cam_ZoomAmount</code>                            </td><td>Console float variable  </td><td>How far to zoom in response to the mouse wheel.</td></tr>
<tr><td><code>cam_ZoomSpeedLarge</code>                        </td><td>Console float variable  </td><td>How fast the camera actually moves in response to a large zoom.</td></tr>
<tr><td><code>cam_ZoomSpeedSmall</code>                        </td><td>Console float variable  </td><td>How fast the camera actually moves in response to a small zoom.</td></tr>
<tr><td><code>ClearStats</code> [stat]                         </td><td>Console command         </td><td>Clear stats starting with given parent</td></tr>
<tr><td><code>CON_Echo</code>                                  </td><td>Console command         </td><td>Echo out input to function.</td></tr>
<tr><td><code>CON_ExecuteLastCommand</code>                    </td><td>Console command         </td><td>Repeat the last command.</td></tr>
<tr><td><code>CON_ListCommands</code>                          </td><td>Console command         </td><td>List all console commands and variables.</td></tr>
<tr><td><code>con_TestVar</code>                               </td><td>Console integer variable</td><td>Test variable - not used.</td></tr>
<tr><td><code>con_TestVarBool</code>                           </td><td>Console boolean variable</td><td>Test variable - not used.</td></tr>
<tr><td><code>con_TestVarFloat</code>                          </td><td>Console float variable  </td><td>Test variable - not used.</td></tr>
<tr><td><code>con_TestVarStr</code>                            </td><td>Console string variable </td><td>Test variable - not used.</td></tr>
<tr><td><code>con_TestVarUByte</code>                          </td><td>Console byte variable   </td><td>Test variable - not used.</td></tr>
<tr><td><code>CopySelectedUnitsToClipboard</code>              </td><td>Console command         </td><td>Copy all the selected units to the clipboard.</td></tr>
<tr><td><code>CreateProp</code>                                </td><td>Console command         </td><td>Spawn a prop underneath the mouse cursor</td></tr>
<tr><td><code>CreateUnit</code>                                </td><td>Console command         </td><td>spawn a unit by id at the mouse cursor or specified location, case sensitive</td></tr>
<tr><td><code>d3d_AntiAliasingSamples</code> [samples]         </td><td>Console command         </td><td></td></tr>
<tr><td><code>d3d_ForceDirect3DDebugEnabled</code>             </td><td>Console boolean variable</td><td>Disable shader optimization and allow D3D debugging.</td></tr>
<tr><td><code>d3d_ForceSoftwareVP</code>                       </td><td>Console boolean variable</td><td>Force D3d to do vertex processing in software.</td></tr>
<tr><td><code>d3d_NoPureDevice</code>                          </td><td>Console boolean variable</td><td>Use a non-pure D3D hardware device.</td></tr>
<tr><td><code>d3d_UseRefRast</code>                            </td><td>Console boolean variable</td><td>Force D3d to do rasterization in software.</td></tr>
<tr><td><code>d3d_WindowsCursor</code>                         </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>DamageUnit</code> amount                         </td><td>Sim command             </td><td>Damage the selected unit (negative values heal)</td></tr>
<tr><td><code>dbg</code> [<code>Collision</code> | <code>Grid</code> | <code>NavPath</code> | <code>NavSteering</code> | <code>NavWayPoints</code> | <code>Radar</code> | <code>Weapons</code>]</code>
                                                               </td><td>Console command         </td><td>Enable/Disable debug overlays</td></tr>
<tr><td><code>dbg_Metronome</code>                             </td><td>Console boolean variable</td><td>Tick a metronome every tick.</td></tr>
<tr><td><code>Debug_Assert</code>                              </td><td>Console command         </td><td>Fail an assertion (for debugging purposes)</td></tr>
<tr><td><code>Debug_Crash</code>                               </td><td>Console command         </td><td>Cause a crash (for debugging purposes)</td></tr>
<tr><td><code>Debug_Error</code>                               </td><td>Console command         </td><td>Log an error string (for debugging purposes)</td></tr>
<tr><td><code>debug_movie</code>                               </td><td>Console boolean variable</td><td>debug movie output</td></tr>
<tr><td><code>Debug_Throw</code>                               </td><td>Console command         </td><td>Throw a std::exception.</td></tr>
<tr><td><code>Debug_Warn</code>                                </td><td>Console command         </td><td>Log a warning string (for debugging purposes)</td></tr>
<tr><td><code>DebugAIStatesOff</code>                          </td><td>Sim command             </td><td>show debug information of the selected units</td></tr>
<tr><td><code>DebugAIStatesOn</code>                           </td><td>Sim command             </td><td>does nothing with the selection</td></tr>
<tr><td><code>DebugClearBuildTemplates</code>                  </td><td>Console command         </td><td>debug clear and disable the build templates.</td></tr>
<tr><td><code>DebugDumpArmyStats</code> army-index             </td><td>Sim command             </td><td>Dump current stats for army index.</td></tr>
<tr><td><code>DebugGenerateBuildTemplateFromSelection</code>   </td><td>Console command         </td><td>debug generate and enable build templates from the current selection.</td></tr>
<tr><td><code>DebugMoveCamera</code>                           </td><td>Console command         </td><td>Debug function for moving the camera in sim script.</td></tr>
<tr><td><code>DebugSetConsumptionActive</code>                 </td><td>Console command         </td><td>debug function to turn selected units consumption of resources into active state</td></tr>
<tr><td><code>DebugSetConsumptionInActive</code>               </td><td>Console command         </td><td>debug function to turn selected units consumption of resources into inactive state</td></tr>
<tr><td><code>DebugSetPlayableRect</code>                      </td><td>Console command         </td><td>Set the playable rect of the map (minX, minZ, maxX, maxZ).</td></tr>
<tr><td><code>DebugSetProductionActive</code>                  </td><td>Console command         </td><td>debug function to turn selected units production of resources into active state</td></tr>
<tr><td><code>DebugSetProductionInActive</code>                </td><td>Console command         </td><td>debug function to turn selected units production of resources into inactive state</td></tr>
<tr><td><code>DestroyAll</code>                                </td><td>Console command         </td><td>Destroy all units.  If any optional army indices are supplied, destroy those army's units.</td></tr>
<tr><td><code>DestroySelectedUnits</code>                      </td><td>Console command         </td><td>destroy selected units.</td></tr>
<tr><td><code>DoSimCommand</code>                              </td><td>Console command         </td><td>do a sim command.</td></tr>
<tr><td><code>dump_Frame</code>                                </td><td>Console command         </td><td>Dump a single video frame. A directory can be specified, otherwise it will prompt for one.</td></tr>
<tr><td><code>dump_Frames</code>                               </td><td>Console command         </td><td>Toggle dumping of video frames.</td></tr>
<tr><td><code>dump_outputFrameNumber</code>                    </td><td>Console integer variable</td><td>Starting frame to dump on</td></tr>
<tr><td><code>dump_Rate</code>                                 </td><td>Console float variable  </td><td>Frame rate to use for movie dumps</td></tr>
<tr><td><code>DumpActiveLoops</code>                           </td><td>Console command         </td><td>List all active entity loops</td></tr>
<tr><td><code>DumpCamera</code>                                </td><td>Console command         </td><td>Dump out camera position data for the editor</td></tr>
<tr><td><code>DumpPreloadedTextures</code>                     </td><td>Console command         </td><td>Dump debug texture info</td></tr>
<tr><td><code>DumpUnits</code>                                 </td><td>Console command         </td><td>Print out units in play</td></tr>
<tr><td><code>ed_EnableHook</code>                             </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>efx_AttachEmitter</code>                         </td><td>Console command         </td><td>Attach an emitter to selected unit, must specify bone name and blueprint</td></tr>
<tr><td><code>EFX_CreateEmitterWindow</code>                   </td><td>Console command         </td><td>Create emitter control window</td></tr>
<tr><td><code>efx_NewEmitter</code>                            </td><td>Console command         </td><td>Create an emitter, must specify blueprint</td></tr>
<tr><td><code>efx_ParticleWaterSurface</code>                  </td><td>Console float variable  </td><td>Sort order at which particles start rendering under water</td></tr>
<tr><td><code>efx_WaterOffset</code>                           </td><td>Console float variable  </td><td>Amount that particles which are clamped to the waters surfaces are offset from it.</td></tr>
<tr><td><code>efx_WaveCutoff</code>                            </td><td>Console float variable  </td><td>Shoreline LOD cutoff</td></tr>
<tr><td><code>EndLoggingStats</code>                           </td><td>Console command         </td><td>End logging stats</td></tr>
<tr><td><code>ExecutePasteBuffer</code>                        </td><td>Console command         </td><td>Execute paste buffer in clipboard.</td></tr>
<tr><td><code>exit</code>                                      </td><td>Console command         </td><td>Exit the application.</td></tr>
<tr><td><code>FindUnit</code>                                  </td><td>Console command         </td><td>Find a unit by a (case insensitive) string contained in its description.</td></tr>
<tr><td><code>fog_DistanceFog</code>                           </td><td>Console boolean variable</td><td>Distance fog enabled?</td></tr>
<tr><td><code>fog_OffsetMultiplier</code>                      </td><td>Console float variable  </td><td>amount to fudge offset by to make fog go away as we zoom out</td></tr>
<tr><td><code>GetVersion</code>                                </td><td>Console command         </td><td>Get game version</td></tr>
<tr><td><code>graphics_Fidelity</code>                         </td><td>Console integer variable</td><td>current graphics fidelity setting</td></tr>
<tr><td><code>graphics_FidelitySupported</code>                </td><td>Console integer variable</td><td>maximum graphics fidelity supported</td></tr>
<tr><td><code>imap_debug</code>                                </td><td>Sim boolean variable    </td><td>Toggle influence map debug info.</td></tr>
<tr><td><code>imap_debug_grid</code>                           </td><td>Sim boolean variable    </td><td>Toggle influence map debug grid info.</td></tr>
<tr><td><code>imap_debug_grid_army</code>                      </td><td>Sim integer variable    </td><td>Set influence map debug grid for which army threat type.</td></tr>
<tr><td><code>imap_debug_grid_type</code>                      </td><td>Sim integer variable    </td><td>Set influence map debug grid threat type.</td></tr>
<tr><td><code>imap_debug_path_graph</code>                     </td><td>Sim boolean variable    </td><td>Toggle map hints path graph.</td></tr>
<tr><td><code>IN_BindKey</code>                                </td><td>Console command         </td><td>Specify a key combo and a console command, binds console command to key</td></tr>
<tr><td><code>IN_DumpKeyBindings</code>                        </td><td>Console command         </td><td>Shows all the key bindings</td></tr>
<tr><td><code>IN_DumpKeyNames</code>                           </td><td>Console command         </td><td>Shows all the key names</td></tr>
<tr><td><code>IN_SetKeyName</code>                             </td><td>Console command         </td><td>Set a key name to map to a key code</td></tr>
<tr><td><code>IssueCommand</code>                              </td><td>Console command         </td><td>Issue the buildSilo/dive/stop command to the selected units.</td></tr>
<tr><td><code>KillAll</code>                                   </td><td>Console command         </td><td>Kill all units</td></tr>
<tr><td><code>KillSelectedUnits</code>                         </td><td>Console command         </td><td>kill selected units.</td></tr>
<tr><td><code>lob_IgnoreNames</code>                           </td><td>Console string variable </td><td>Comma seperated list of names of people to ignore.  For debugging purposes.</td></tr>
<tr><td><code>Log</code>                                       </td><td>Console command         </td><td>Log a string (for debugging purposes)</td></tr>
<tr><td><code>LotsOfProps</code>                               </td><td>Console command         </td><td>spawn 100 props all over the map 2nd Arg = name of prop</td></tr>
<tr><td><code>LUA</code>                                       </td><td>Console command         </td><td>Run a bit of lua code.</td></tr>
<tr><td><code>LUADOC</code>                                    </td><td>Console command         </td><td>Dump out documentation for Lua functions</td></tr>
<tr><td><code>mesh_Rebatch</code>                              </td><td>Console command         </td><td>Override mesh batch settings</td></tr>
<tr><td><code>NeedRefuelThresholdRatio</code>                  </td><td>Sim float variable      </td><td>Start looking for refueling platform when fuel ratio drops below this point</td></tr>
<tr><td><code>NeedRepairThresholdRatio</code>                  </td><td>Sim float variable      </td><td>Start looking for refueling platform when health ratio drops below this point</td></tr>
<tr><td><code>net_AckDelay</code>                              </td><td>Console integer variable</td><td>Number of milliseconds to delay before sending ACKs</td></tr>
<tr><td><code>net_CompressionMethod</code>                     </td><td>Console integer variable</td><td>Compression method, 0=none, 1=deflate.  Only takes effect when connections are first established.</td></tr>
<tr><td><code>net_DebugCrash</code>                            </td><td>Console boolean variable</td><td>If true, crash.</td></tr>
<tr><td><code>net_DebugLevel</code>                            </td><td>Console integer variable</td><td>Amount of network debug spew</td></tr>
<tr><td><code>net_Lag</code>                                   </td><td>Console float variable  </td><td>Lag, in milliseconds.</td></tr>
<tr><td><code>net_LogPackets</code>                            </td><td>Console boolean variable</td><td>Log all incomming/outgoing packets.</td></tr>
<tr><td><code>net_MaxBacklog</code>                            </td><td>Console integer variable</td><td>Maximum number of bytes to backlog to any one client.</td></tr>
<tr><td><code>net_MaxResendDelay</code>                        </td><td>Console integer variable</td><td>Maximum number of milliseconds to delay before resending a packet.</td></tr>
<tr><td><code>net_MaxSendRate</code>                           </td><td>Console integer variable</td><td>Maximum number of bytes to send per second to any one client.</td></tr>
<tr><td><code>net_MinResendDelay</code>                        </td><td>Console integer variable</td><td>Minimum number of milliseconds to delay before resending a packet.</td></tr>
<tr><td><code>net_ResendDelayBias</code>                       </td><td>Console integer variable</td><td>The resend delay is ping*new_ResendPingMultiplier+net_ResendDelayBias.</td></tr>
<tr><td><code>net_ResendPingMultiplier</code>                  </td><td>Console float variable  </td><td>The resend delay is ping*new_ResendPingMultiplier+net_ResendDelayBias.</td></tr>
<tr><td><code>net_SendDelay</code>                             </td><td>Console integer variable</td><td>Number of milliseconds to delay before sending Data</td></tr>
<tr><td><code>NoDamage</code>                                  </td><td>Sim boolean variable    </td><td>Disables all damage to units when set.</td></tr>
<tr><td><code>p4_Edit</code>                                   </td><td>Console command         </td><td>Check out file(s) from perfoce</td></tr>
<tr><td><code>p4_IsOpenedForEdit</code>                        </td><td>Console command         </td><td>Is the specified file opened for edit?</td></tr>
<tr><td><code>path_ArmyBudget</code>                           </td><td>Sim integer variable    </td><td>Budget for each army to do pathfinding each tick</td></tr>
<tr><td><code>path_BackgroundBudget</code>                     </td><td>Sim integer variable    </td><td>Maximum number of steps to run pathfinder in background</td></tr>
<tr><td><code>path_BackgroundUpdate</code>                     </td><td>Sim boolean variable    </td><td>Update pathfinding tables in background</td></tr>
<tr><td><code>path_GeneratePreview</code>                      </td><td>Console command         </td><td>Do a pathfind for the UI preview</td></tr>
<tr><td><code>path_MaxInstantWorkUnits</code>                  </td><td>Sim integer variable    </td><td>Budget for instant pathfinds by the AI</td></tr>
<tr><td><code>path_TimeoutPreview</code>                       </td><td>Sim integer variable    </td><td>Maximum number of ticks to allow pathfinder preview to take</td></tr>
<tr><td><code>path_UnreachableTimeoutSearchSteps</code>        </td><td>Sim integer variable    </td><td>Maximum number of ticks to allow a single pathfind to take for an unreachable path</td></tr>
<tr><td><code>PathDebug</code>                                 </td><td>Console command         </td><td>Debug the path finder</td></tr>
<tr><td><code>PopupCreateUnitMenu</code>                       </td><td>Console command         </td><td>Popup the create unit menu.</td></tr>
<tr><td><code>PrintStats</code>                                </td><td>Console command         </td><td>Test the stat system</td></tr>
<tr><td><code>ProcessInfoPair</code>                           </td><td>Console command         </td><td>set the assist mode flag for the selected units.</td></tr>
<tr><td><code>Purge</code>                                     </td><td>Console command         </td><td>Purge all entities of a specified type <shield|projectile|unit|all>.  If any optional army indices are supplied, destroy those army's entities.</td></tr>
<tr><td><code>quit</code>                                      </td><td>Console command         </td><td>Quit the session.</td></tr>
<tr><td><code>RandomElevationOffset</code>                     </td><td>Sim float variable      </td><td>Alter random non-combat elevation offset so plane don't all stick on the same plane</td></tr>
<tr><td><code>range_Fill</code>                                </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>range_InnerThicknessCoeff</code>                 </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>range_OuterThicknessCoeff</code>                 </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>range_RenderBuild</code>                         </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>range_RenderHighlighted</code>                   </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>range_RenderSelected</code>                      </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>recon_debug</code>                               </td><td>Console integer variable</td><td>Show debug recon info for specified army index</td></tr>
<tr><td><code>ReconFlush</code>                                </td><td>Sim command             </td><td>Flush all recon databases (destroys all blips)</td></tr>
<tr><td><code>ren_BandwidthDisplayKernel</code>                </td><td>Console float variable  </td><td>Width of bandwidth filter (in seconds).</td></tr>
<tr><td><code>ren_BandwidthDisplaySeconds</code>               </td><td>Console float variable  </td><td>Number of seconds of bandwidth data to display.</td></tr>
<tr><td><code>ren_Beams</code>                                 </td><td>Console boolean variable</td><td>Render the beam fx.</td></tr>
<tr><td><code>ren_BgLowerBound</code>                          </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>ren_bicubicnormals</code>                        </td><td>Console boolean variable</td><td>Sample normal map basis using bicubic filter</td></tr>
<tr><td><code>ren_Bloom</code>                                 </td><td>Console boolean variable</td><td>Render Blooms?</td></tr>
<tr><td><code>ren_BloomBlurCount</code>                        </td><td>Console integer variable</td><td>Bloom Blur Count</td></tr>
<tr><td><code>ren_BloomBlurKernelScale</code>                  </td><td>Console float variable  </td><td>Amount to scale blurred amount by.</td></tr>
<tr><td><code>ren_BloomGlowCopyScale</code>                    </td><td>Console float variable  </td><td>Scale when copying glowing stuff to glow buffer before blur</td></tr>
<tr><td><code>ren_BorderSize</code>                            </td><td>Console float variable  </td><td>Size of edge border</td></tr>
<tr><td><code>ren_ClipDecalLevel</code>                        </td><td>Console integer variable</td><td>Level at which we clip decals for super quick reject</td></tr>
<tr><td><code>ren_ClipDecals</code>                            </td><td>Console boolean variable</td><td>Clip Decals vertex count</td></tr>
<tr><td><code>ren_Clutter</code>                               </td><td>Console boolean variable</td><td>Render clutter</td></tr>
<tr><td><code>ren_ClutterRadius</code>                         </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>ren_DecalAlbedoLodCutoff</code>                  </td><td>Console float variable  </td><td>Fudge factor for decal cutoff on zoom out for albedos</td></tr>
<tr><td><code>ren_DecalFadeFraction</code>                     </td><td>Console float variable  </td><td>fraction (0..1) of their range that decals start to fade</td></tr>
<tr><td><code>ren_DecalFidelity</code>                         </td><td>Console integer variable</td><td></td></tr>
<tr><td><code>ren_DecalFlatTol</code>                          </td><td>Console float variable  </td><td>flatness tolerance</td></tr>
<tr><td><code>ren_DecalNormalLodCutoff</code>                  </td><td>Console float variable  </td><td>Fudge factor for decal cutoff on zoom out for normals</td></tr>
<tr><td><code>ren_DecalOverDraw</code>                         </td><td>Console boolean variable</td><td>Render overdraw display for decals</td></tr>
<tr><td><code>ren_Decals</code>                                </td><td>Console boolean variable</td><td>Render Terrain Decals.</td></tr>
<tr><td><code>ren_ErrorCache</code>                            </td><td>Console boolean variable</td><td>use error threshold cache?</td></tr>
<tr><td><code>ren_fog</code>                                   </td><td>Console boolean variable</td><td>Do we render fog of war, rendering only no effect on database.</td></tr>
<tr><td><code>ren_FogIntensity</code>                          </td><td>Console integer variable</td><td>intensity of gray fog</td></tr>
<tr><td><code>ren_FogOfWar</code>                              </td><td>Console boolean variable</td><td>Draw terrain with fog-of-war.</td></tr>
<tr><td><code>ren_ForceUpdateMinimapTerrain</code>             </td><td>Console boolean variable</td><td>Update the terrain tesselation/decals if it's a minimap</td></tr>
<tr><td><code>ren_FrameTimeSeconds</code>                      </td><td>Console float variable  </td><td>Number of seconds to display.</td></tr>
<tr><td><code>ren_Fx</code>                                    </td><td>Console boolean variable</td><td>Render FX?</td></tr>
<tr><td><code>ren_GenerateMesh</code>                          </td><td>Console boolean variable</td><td>Generate a new mesh or use the old one?</td></tr>
<tr><td><code>ren_glowingDecals</code>                         </td><td>Console boolean variable</td><td>Render glowing decals</td></tr>
<tr><td><code>ren_HideSecondary</code>                         </td><td>Console boolean variable</td><td>Hide secondary views</td></tr>
<tr><td><code>ren_IgnoreDecalLOD</code>                        </td><td>Console boolean variable</td><td>Force decals to render regardless of LOD</td></tr>
<tr><td><code>ren_MapBorderAdd</code>                          </td><td>Console float variable  </td><td>Add a mesh to the map border list</td></tr>
<tr><td><code>ren_MapBorderClear</code>                        </td><td>Console float variable  </td><td>Clear all map border meshes</td></tr>
<tr><td><code>ren_MeshDissolve</code>                          </td><td>Console float variable  </td><td>Fade mesh alpha from 1.0 to 0.0</td></tr>
<tr><td><code>ren_MeshDissolveCutoff</code>                    </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>ren_MeshSkinned</code>                           </td><td>Console boolean variable</td><td>toggle rendering of meshes which have and use skeletons</td></tr>
<tr><td><code>ren_MeshStatic</code>                            </td><td>Console boolean variable</td><td>toggle rendering of meshes which do not have or ignore skeletons</td></tr>
<tr><td><code>ren_MipSkipLevels</code>                         </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>ren_NewFogUpdate</code>                          </td><td>Console boolean variable</td><td>Use new fog update code</td></tr>
<tr><td><code>ren_NewPipeline</code>                           </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>ren_NormalDecals</code>                          </td><td>Console boolean variable</td><td>Render Normal Decals</td></tr>
<tr><td><code>ren_Oblivion</code>                              </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>ren_OnlyFirstView</code>                         </td><td>Console boolean variable</td><td>Render only the first view in the list</td></tr>
<tr><td><code>ren_PlayableBoundary</code>                      </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>ren_Ranges</code>                                </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>ren_Reflection</code>                            </td><td>Console boolean variable</td><td>Render reflection?</td></tr>
<tr><td><code>ren_Refraction</code>                            </td><td>Console boolean variable</td><td>Render refraction?</td></tr>
<tr><td><code>ren_RegenShore</code>                            </td><td>Console boolean variable</td><td>Regenerate shoreline (editor only)</td></tr>
<tr><td><code>ren_RenderNothing</code>                         </td><td>Console boolean variable</td><td>Render nothing?</td></tr>
<tr><td><code>ren_Select</code>                                </td><td>Console boolean variable</td><td>Render select meshes?</td></tr>
<tr><td><code>ren_SelectBoxes</code>                           </td><td>Console boolean variable</td><td>Toggle selection box rendering</td></tr>
<tr><td><code>ren_SelectBracketMinPixelSize</code>             </td><td>Console float variable  </td><td>Minimum selection bracket thickness in pixels.</td></tr>
<tr><td><code>ren_SelectBracketSize</code>                     </td><td>Console float variable  </td><td>Default selection bracket thickness</td></tr>
<tr><td><code>ren_SelectColor</code>                           </td><td>Console float variable  </td><td>What color do we want the selection box?</td></tr>
<tr><td><code>ren_SelectionHeightFudge</code>                  </td><td>Console float variable  </td><td>How far off the ground selection boxes are fudged</td></tr>
<tr><td><code>ren_SelectionSizeFudge</code>                    </td><td>Console float variable  </td><td>How much selection box extents are fudged (multiplier)</td></tr>
<tr><td><code>ren_ShadowBias</code>                            </td><td>Console float variable  </td><td>Constant shadow bias</td></tr>
<tr><td><code>ren_ShadowBlur</code>                            </td><td>Console boolean variable</td><td>Toggle shadow blurring</td></tr>
<tr><td><code>ren_ShadowCoeff</code>                           </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>ren_ShadowLOD</code>                             </td><td>Console float variable  </td><td>At what LODMetric do we stop rendering shadows</td></tr>
<tr><td><code>ren_Shadows</code>                               </td><td>Console boolean variable</td><td>Render Shadows?</td></tr>
<tr><td><code>ren_ShadowSize</code>                            </td><td>Console integer variable</td><td>Sizeof shadow texture</td></tr>
<tr><td><code>ren_ShoreErrorCoeff</code>                       </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>ren_Shoreline</code>                             </td><td>Console boolean variable</td><td>Render shoreline</td></tr>
<tr><td><code>ren_ShorelineCutoff</code>                       </td><td>Console float variable  </td><td>Shoreline LOD cutoff</td></tr>
<tr><td><code>ren_ShowBandwidthUsage</code>                    </td><td>Console boolean variable</td><td>Show the amount of network bandwidth we are using.</td></tr>
<tr><td><code>ren_ShowBoneNames</code>                         </td><td>Console boolean variable</td><td>Show bone names</td></tr>
<tr><td><code>ren_ShowDirtyTerrain</code>                      </td><td>Console boolean variable</td><td>Show or hide the dirty terrain bits.</td></tr>
<tr><td><code>ren_ShowFrameTimes</code>                        </td><td>Console boolean variable</td><td>Graphically show the frame times.</td></tr>
<tr><td><code>ren_ShowNetworkStats</code>                      </td><td>Console boolean variable</td><td>Show various network stats.</td></tr>
<tr><td><code>ren_ShowNormals</code>                           </td><td>Console boolean variable</td><td>Variable to track show/hide normals rendering.</td></tr>
<tr><td><code>ren_ShowSkeletons</code>                         </td><td>Console boolean variable</td><td>Show mesh skeletons</td></tr>
<tr><td><code>ren_ShowWireframe</code>                         </td><td>Console boolean variable</td><td>Variable to track show/hide wireframe rendering.</td></tr>
<tr><td><code>ren_Skirt</code>                                 </td><td>Console boolean variable</td><td>Use new fog update code</td></tr>
<tr><td><code>ren_SkyDome</code>                               </td><td>Console boolean variable</td><td>Render sky</td></tr>
<tr><td><code>ren_Splats</code>                                </td><td>Console boolean variable</td><td>Render Terrain splats.</td></tr>
<tr><td><code>ren_SyncTerrainLOD</code>                        </td><td>Console float variable  </td><td>Distance at which to start display terrain sync changes</td></tr>
<tr><td><code>ren_TeamColorLookupCount</code>                  </td><td>Console integer variable</td><td>Number of 'channels' in team color lookup texture.</td></tr>
<tr><td><code>ren_Terrain</code>                               </td><td>Console boolean variable</td><td>Show or hide the terrain.</td></tr>
<tr><td><code>ren_Trees</code>                                 </td><td>Console boolean variable</td><td>Show or hide the trees.</td></tr>
<tr><td><code>ren_TTerrainGlow</code>                          </td><td>Console boolean variable</td><td>Render the terrain using TTerrainGlow</td></tr>
<tr><td><code>ren_Ui</code>                                    </td><td>Console boolean variable</td><td>Render UI?</td></tr>
<tr><td><code>ren_UnitSelectionScale</code>                    </td><td>Console float variable  </td><td>How much unit selection box extents are scaled (multiplier)</td></tr>
<tr><td><code>ren_UnitSilhouette</code>                        </td><td>Console boolean variable</td><td></td></tr>
<tr><td><code>ren_ViewError</code>                             </td><td>Console float variable  </td><td></td></tr>
<tr><td><code>ren_Water</code>                                 </td><td>Console boolean variable</td><td>Show or hide the water.</td></tr>
<tr><td><code>ren_WorldBorder</code>                           </td><td>Console boolean variable</td><td>Render UI world border frame?</td></tr>
<tr><td><code>RenameUnit</code>                                </td><td>Console command         </td><td>Give selected unit a custom name, or with no parameters print name</td></tr>
<tr><td><code>res_AfterPrefetchDelay</code>                    </td><td>Console integer variable</td><td>Number of milliseconds to nap after prefetching something.  So the prefetcher thread doesn't bog us down too much.</td></tr>
<tr><td><code>res_EnablePrefetching</code>                     </td><td>Console boolean variable</td><td>If true, enable prefetching.</td></tr>
<tr><td><code>res_PrefetcherActivityDelay</code>               </td><td>Console integer variable</td><td>Number of seconds to delay prefetching after there is foreground disk activity.</td></tr>
<tr><td><code>res_SpewLoadSpam</code>                          </td><td>Console boolean variable</td><td>If true, spew spam with each resource load.</td></tr>
<tr><td><code>rule_BlueprintReloadDelay</code>                 </td><td>Console float variable  </td><td>seconds to delay before reloading a blueprint once we notice that it has changed.</td></tr>
<tr><td><code>rule_Paranoid</code>                             </td><td>Console integer variable</td><td>Paranoid mode for RULE system, print all error messages.</td></tr>
<tr><td><code>SallyShears</code>                               </td><td>Sim command             </td><td>Toggle reveal entire map.</td></tr>
<tr><td><code>SC_AntiAliasingSamples</code>                    </td><td>Console command         </td><td></td></tr>
<tr><td><code>SC_CameraScaleLOD</code>                         </td><td>Console command         </td><td></td></tr>
<tr><td><code>SC_CreateEntityDialog</code>                     </td><td>Console command         </td><td>Create object editing box for the primary selected unit</td></tr>
<tr><td><code>sc_FrameTimeClamp</code>                         </td><td>Console float variable  </td><td>Minimum time between frames, in milliseconds</td></tr>
<tr><td><code>SC_LuaDebugger</code>                            </td><td>Console command         </td><td>Open Lua debugger window</td></tr>
<tr><td><code>SC_PrimaryAdapter</code>                         </td><td>Console command         </td><td></td></tr>
<tr><td><code>SC_SecondaryAdapter</code>                       </td><td>Console command         </td><td></td></tr>
<tr><td><code>sc_SkipIntro</code>                              </td><td>Console boolean variable</td><td>Skip intro movies</td></tr>
<tr><td><code>SC_StartMemoryLog</code>                         </td><td>Console command         </td><td>Start up memory logging to filename</td></tr>
<tr><td><code>SC_StopMemoryLog</code>                          </td><td>Console command         </td><td>Stop memory logging</td></tr>
<tr><td><code>SC_ToggleCursorClip</code>                       </td><td>Console command         </td><td>Set the cursor clip to either the pre-launch clip or the current clip</td></tr>
<tr><td><code>SC_VerticalSync</code>                           </td><td>Console command         </td><td></td></tr>
<tr><td><code>ScenarioMethod</code>                            </td><td>Console command         </td><td>Run a scenario-specific command</td></tr>
<tr><td><code>SetArmyColor</code>                              </td><td>Console command         </td><td>SetArmyColor(army,r,g,b)</td></tr>
<tr><td><code>SetFocusArmy</code>                              </td><td>Console command         </td><td>Pass in army index or -1</td></tr>
<tr><td><code>shadow_Fidelity</code>                           </td><td>Console integer variable</td><td>current shadow fidelity setting</td></tr>
<tr><td><code>shadow_FidelitySupported</code>                  </td><td>Console integer variable</td><td>maximum shadow fidelity supported</td></tr>
<tr><td><code>ShowArmyStats</code>                             </td><td>Console command         </td><td>Show engine statistics</td></tr>
<tr><td><code>ShowRaisedPlatforms</code>                       </td><td>Sim boolean variable    </td><td>Turns on or off rendering of raised platform for tweaking and setting up purposes</td></tr>
<tr><td><code>ShowStats</code>                                 </td><td>Console command         </td><td>Show engine statistics</td></tr>
<tr><td><code>sim_ChecksumPeriod</code>                        </td><td>Sim integer variable    </td><td>How many beats between checksums.</td></tr>
<tr><td><code>sim_DebugCheats</code>                           </td><td>Console boolean variable</td><td>Log a backtrace when we detect a cheat.</td></tr>
<tr><td><code>sim_DebugCrash</code>                            </td><td>Console command         </td><td>Crash the sim.</td></tr>
<tr><td><code>sim_DebugDelay</code>                            </td><td>Console integer variable</td><td>Milliseconds to delay each sim tick to simulate a slow sim.</td></tr>
<tr><td><code>sim_Gravity</code>                               </td><td>Console command         </td><td>Show or change the current gravity.  Units are ogrids/(second^2)</td></tr>
<tr><td><code>sim_Interlocked</code>                           </td><td>Console boolean variable</td><td>If true, force the sim and UI threads to run interlocked.</td></tr>
<tr><td><code>sim_IssueThreadDebugLevel</code>                 </td><td>Console integer variable</td><td>How much debug spam to spew from the issue thread.</td></tr>
<tr><td><code>sim_KeepAllLogFiles</code>                       </td><td>Console boolean variable</td><td>If true, keep all long files instead of just the ones for beats that appear out-of-sync.</td></tr>
<tr><td><code>sim_LogSize</code>                               </td><td>Console integer variable</td><td>How many ticks to log before flushing files.</td></tr>
<tr><td><code>sim_ReportCheats</code>                          </td><td>Console boolean variable</td><td>Report cheating when cheats are enabled.</td></tr>
<tr><td><code>sim_ShowDamage</code>                            </td><td>Console boolean variable</td><td>Show debug damage info</td></tr>
<tr><td><code>sim_TestFunc</code>                              </td><td>Console command         </td><td>Test function - not used.</td></tr>
<tr><td><code>sim_TestVar</code>                               </td><td>Sim integer variable    </td><td>Test variable - not used.</td></tr>
<tr><td><code>sim_TestVarBool</code>                           </td><td>Sim boolean variable    </td><td>Test variable - not used.</td></tr>
<tr><td><code>sim_TestVarFloat</code>                          </td><td>Sim float variable      </td><td>Test variable - not used.</td></tr>
<tr><td><code>sim_TestVarStr</code>                            </td><td>Sim string variable     </td><td>Test variable - not used.</td></tr>
<tr><td><code>sim_TestVarUByte</code>                          </td><td>Sim char variable       </td><td>Test variable - not used.</td></tr>
<tr><td><code>SimAssert</code>                                 </td><td>Console command         </td><td>Fail an assertion (for debugging purposes)</td></tr>
<tr><td><code>SimCrash</code>                                  </td><td>Console command         </td><td>Cause a crash (for debugging purposes)</td></tr>
<tr><td><code>SimError</code>                                  </td><td>Console command         </td><td>Log an error string (for debugging purposes)</td></tr>
<tr><td><code>SimLog</code>                                    </td><td>Console command         </td><td>Log a string (for debugging purposes)</td></tr>
<tr><td><code>SimLua</code>                                    </td><td>Console command         </td><td>Run some lua code in the sim's Lua.</td></tr>
<tr><td><code>SimWarn</code>                                   </td><td>Console command         </td><td>Log a warning string (for debugging purposes)</td></tr>
<tr><td><code>SkipUIChecks</code>                              </td><td>Console boolean variable</td><td>Don't perform any command validation in UI</td></tr>
<tr><td><code>snd_CheckDistance</code>                         </td><td>Console boolean variable</td><td>Do distance checks for sound culling.</td></tr>
<tr><td><code>snd_CheckLOS</code>                              </td><td>Console boolean variable</td><td>Do LOS checks for sound culling.</td></tr>
<tr><td><code>snd_ExtraDoWorkCalls</code>                      </td><td>Console boolean variable</td><td>Enable mid-frame DoWork calls.</td></tr>
<tr><td><code>snd_SpewSound</code>                             </td><td>Console boolean variable</td><td>Spew debug sound info</td></tr>
<tr><td><code>StartCommandMode</code>                          </td><td>Console command         </td><td>Set the UI context for some commands.</td></tr>
<tr><td><code>TeleportSelectedUnits</code>                     </td><td>Console command         </td><td>teleport selected units.</td></tr>
<tr><td><code>timestamp</code>                                 </td><td>Console command         </td><td>Dump out EXE timestamp</td></tr>
<tr><td><code>TrackStats</code>                                </td><td>Console command         </td><td>Begin/End tracking stats of selected units.</td></tr>
<tr><td><code>tree_AccelFactor</code>                          </td><td>Sim float variable      </td><td>How quickly falling trees accelerate</td></tr>
<tr><td><code>tree_DampFactor</code>                           </td><td>Sim float variable      </td><td>Damping on swaying trees (0 to 1)</td></tr>
<tr><td><code>tree_SpringFactor</code>                         </td><td>Sim float variable      </td><td>How quickly swaying trees spring back</td></tr>
<tr><td><code>tree_UprootFactor</code>                         </td><td>Sim float variable      </td><td>How far to raise falling trees up out of the ground</td></tr>
<tr><td><code>ui_AlwaysRenderStrategicIcons</code>             </td><td>Console boolean variable</td><td>When true, strategic icons always render, even when zoomed in</td></tr>
<tr><td><code>UI_ApplySelectionSet</code>                      </td><td>Console command         </td><td>Takes a selection set name and applies the selection</td></tr>
<tr><td><code>ui_ArrowKeysScrollView</code>                    </td><td>Console boolean variable</td><td>Toggle if the arrow keys scroll the main view</td></tr>
<tr><td><code>ui_BuildPlaceTarmacAlpha</code>                  </td><td>Console float variable  </td><td>Tarmac alpha for buildings that are about to be placed</td></tr>
<tr><td><code>ui_CommandClickScale</code>                      </td><td>Console float variable  </td><td>Scale applied to the click distance size of command waypoints</td></tr>
<tr><td><code>ui_CommandGraphMaxNodeUnits</code>               </td><td>Console integer variable</td><td>Limits the size of the waypoints</td></tr>
<tr><td><code>UI_CreateHead1Map</code>                         </td><td>Console command         </td><td>Destroys anything on head 1 and shows a full screen map in its place</td></tr>
<tr><td><code>ui_CurveSegments</code>                          </td><td>Console integer variable</td><td>How many segments to subdivide curves into</td></tr>
<tr><td><code>ui_CurveSmoothness</code>                        </td><td>Console float variable  </td><td>How big to make curves when drawing command previews</td></tr>
<tr><td><code>ui_CustomNameColor</code>                        </td><td>Console command         </td><td>Color of the custom name display</td></tr>
<tr><td><code>ui_CustomNameFontSize</code>                     </td><td>Console integer variable</td><td>Point size of the custom name display</td></tr>
<tr><td><code>ui_CutsomNameFont</code> <i>[sic]</i>            </td><td>Console string variable </td><td>Font family name of the custom name display</td></tr>
<tr><td><code>ui_DebugAltClick</code>                          </td><td>Console boolean variable</td><td>Enable ALT+Click debug command to switch armies</td></tr>
<tr><td><code>ui_DisableCursorFixing</code>                    </td><td>Console boolean variable</td><td>Allows you to toggle the cursor fixing functionality that is used for the mouse-controlled camera spinning/scrolling</td></tr>
<tr><td><code>ui_DragSelect2D</code>                           </td><td>Console boolean variable</td><td>Use a 2D (screen-space) drag-selection box</td></tr>
<tr><td><code>ui_DrawPathPreview</code>                        </td><td>Console boolean variable</td><td>Turns on/off the arrow line</td></tr>
<tr><td><code>UI_DumpControls</code>                           </td><td>Console command         </td><td>Dumps information about all controls to current log target.</td></tr>
<tr><td><code>UI_DumpControlsUnderCursor</code>                </td><td>Console command         </td><td>Dumps all controls under the cursor to the debug log</td></tr>
<tr><td><code>UI_ExpandCurrentSelection</code>                 </td><td>Console command         </td><td>Expand selection to all units in view that is found in our current selection group</td></tr>
<tr><td><code>ui_ExtractSnapTolerance</code>                   </td><td>Console float variable  </td><td>Sets the extraction unit 'snap-to' tolerance (in meters) for building.  Increase this to make it easier to auto-snap to extraction sites.</td></tr>
<tr><td><code>ui_FootprintMinThickness</code>                  </td><td>Console float variable  </td><td>Mimimum render size for the footprint outline.</td></tr>
<tr><td><code>ui_ForceLifbarsOnEnemy</code> <i>[sic]</i>       </td><td>Console boolean variable</td><td>force lifebars on for enemy units</td></tr>
<tr><td><code>UI_forceWeaponsToYellow</code>                   </td><td>Console boolean variable</td><td>Force all minimap weapon fire to yellow</td></tr>
<tr><td><code>ui_FuelBarColor</code>                           </td><td>Console command         </td><td>The color of the secondary Fuel bar</td></tr>
<tr><td><code>ui_fuelbarHeight</code>                          </td><td>Console float variable  </td><td>size of the fuel bar as a fraction of the bar height</td></tr>
<tr><td><code>ui_FuelEmptyBlinkRate</code>                     </td><td>Console float variable  </td><td>Blink timer scale for empty fuel</td></tr>
<tr><td><code>ui_FuelWarningColor</code>                       </td><td>Console command         </td><td>The color of the feul warning flash</td></tr>
<tr><td><code>ui_KeyboardPanAccelerateMultiplier</code>        </td><td>Console float variable  </td><td>How much faster the camera pans when accelerated</td></tr>
<tr><td><code>ui_KeyboardPanSpeed</code>                       </td><td>Console float variable  </td><td>How fast arrow keys pans camera</td></tr>
<tr><td><code>ui_KeyboardRotateAccelerateMultiplier</code>     </td><td>Console float variable  </td><td>How much faster the camera rotates when accelerated</td></tr>
<tr><td><code>ui_KeyboardRotateSpeed</code>                    </td><td>Console float variable  </td><td>How fast ins/del rotate camera</td></tr>
<tr><td><code>ui_LifeBarBadColor</code>                        </td><td>Console command         </td><td>The color of the lifebar when there is poor health</td></tr>
<tr><td><code>ui_LifeBarBadCutoff</code>                       </td><td>Console float variable  </td><td>The percent of health where the life bar changes from bad to medium</td></tr>
<tr><td><code>ui_LifeBarGoodColor</code>                       </td><td>Console command         </td><td>The color of the lifebar when there is good health</td></tr>
<tr><td><code>ui_LifeBarGoodCutoff</code>                      </td><td>Console float variable  </td><td>The percent of health where the life bar changes from medium to good</td></tr>
<tr><td><code>ui_lifebarHeight</code>                          </td><td>Console float variable  </td><td>height of health/fuel bar in ogrids</td></tr>
<tr><td><code>ui_LifebarLOD</code>                             </td><td>Console float variable  </td><td>LOD Cutoff for health bars</td></tr>
<tr><td><code>ui_LifeBarMedColor</code>                        </td><td>Console command         </td><td>The color of the lifebar when there is medium health</td></tr>
<tr><td><code>ui_LifebarOffset</code>                          </td><td>Console float variable  </td><td>Y Offset in ogrids of all lifebars</td></tr>
<tr><td><code>ui_LifebarWidth</code>                           </td><td>Console float variable  </td><td>width of health/fuel bar in ogrids</td></tr>
<tr><td><code>UI_Lua</code>                                    </td><td>Console command         </td><td>Run lua code in the appropriate UI lua state.</td></tr>
<tr><td><code>UI_MakeSelectionSet</code>                       </td><td>Console command         </td><td>Takes a name, and makes a named selection set from the current selection</td></tr>
<tr><td><code>ui_MaxExtractSnapPixels</code>                   </td><td>Console float variable  </td><td>Allows us to put a pixel cap on the snap tolerance (in case we are zoomed in close.</td></tr>
<tr><td><code>ui_MaxTextLOD</code>                             </td><td>Console float variable  </td><td>LOD level that timer text dissapears</td></tr>
<tr><td><code>ui_MaxWaypointSize</code>                        </td><td>Console float variable  </td><td>Set the maximum pixel size of a waypoint</td></tr>
<tr><td><code>ui_MinExtractSnapPixels</code>                   </td><td>Console float variable  </td><td>Allows us to put a pixel cap on the snap tolerance (in case we are zoomed out relatively far.</td></tr>
<tr><td><code>ui_MinWaypointSize</code>                        </td><td>Console float variable  </td><td>Set the minimum pixel size of a waypoint</td></tr>
<tr><td><code>ui_NisRenderIcons</code>                         </td><td>Console boolean variable</td><td>nis toggle for strat icons, also removes pause and diabled icons</td></tr>
<tr><td><code>ui_PathPreview</code>                            </td><td>Console boolean variable</td><td>Turns on/off the pathfinding preview line</td></tr>
<tr><td><code>ui_PathSmoothness</code>                         </td><td>Console float variable  </td><td>How big to make curves when drawing path preview</td></tr>
<tr><td><code>ui_ProgressBarColor</code>                       </td><td>Console command         </td><td>The color of the secondary Construction Progress bar</td></tr>
<tr><td><code>UI_Quit</code>                                   </td><td>Console command         </td><td>Drives quit behavior of the game depending on the state of the UI</td></tr>
<tr><td><code>ui_RenderCustomNames</code>                      </td><td>Console boolean variable</td><td>toggle custom name display</td></tr>
<tr><td><code>ui_RenderIcons</code>                            </td><td>Console boolean variable</td><td>toggle strategic icons on/off</td></tr>
<tr><td><code>ui_RenderSelectionSetNames</code>                </td><td>Console boolean variable</td><td>toggle selection set names on/off</td></tr>
<tr><td><code>ui_RenderUnitBars</code>                         </td><td>Console boolean variable</td><td>render unit life/fuel bars?</td></tr>
<tr><td><code>UI_RenProectileTrailWidth</code>                 </td><td>Console float variable  </td><td>The half width, in pixels, of the projectile trail</td></tr>
<tr><td><code>UI_RenProjectileArcsSampleInterval</code>        </td><td>Console integer variable</td><td>How often the position is updated for the projectile trail</td></tr>
<tr><td><code>UI_RenProjectileGlow</code>                      </td><td>Console boolean variable</td><td>Toggle projectile icon glow</td></tr>
<tr><td><code>UI_RenProjectileGlowMax</code>                   </td><td>Console float variable  </td><td>Maximum glow alpha on projecile icon</td></tr>
<tr><td><code>UI_RenProjectileGlowMin</code>                   </td><td>Console float variable  </td><td>Minimum glow alpha on projectile icon</td></tr>
<tr><td><code>UI_RenProjectileGlowPeriod</code>                </td><td>Console float variable  </td><td>The period in which the projectile icon glow will pulse from min to max to min</td></tr>
<tr><td><code>UI_RenProjectileIcons</code>                     </td><td>Console boolean variable</td><td>toggle projectile icons on/off</td></tr>
<tr><td><code>UI_RenProjectileTrailColor</code>                </td><td>Console integer variable</td><td>ARGB value of the projectile trail</td></tr>
<tr><td><code>UI_RenResources</code>                           </td><td>Console boolean variable</td><td>toggle resource icons on/off</td></tr>
<tr><td><code>UI_ResetView</code>                              </td><td>Console command         </td><td>Reset a named camera to the default view</td></tr>
<tr><td><code>UI_ResourceLODCutoff</code>                      </td><td>Console float variable  </td><td>When to draw icons instead of resource deposit textures</td></tr>
<tr><td><code>UI_RotateLayout</code>                           </td><td>Console command         </td><td>Cycles through all available layouts</td></tr>
<tr><td><code>UI_RotateSkin</code>                             </td><td>Console command         </td><td>Cycles through all available skins</td></tr>
<tr><td><code>ui_ScreenEdgeScrollView</code>                   </td><td>Console boolean variable</td><td>Toggle if the mouse on the sides of the main window will scroll the view (fullscreen only)</td></tr>
<tr><td><code>UI_SelectAnything</code>                         </td><td>Console boolean variable</td><td>Debug to allow UI to select anything</td></tr>
<tr><td><code>UI_SelectByCategory</code>                       </td><td>Console command         </td><td>Select a set of units by category</td></tr>
<tr><td><code>ui_SelectionSetNamesColor</code>                 </td><td>Console command         </td><td>Color of the selection set names</td></tr>
<tr><td><code>ui_SelectTolerance</code>                        </td><td>Console float variable  </td><td>Sets the unit click tolerance (in pixels) for selection.  Increase this to make units have a larger selection box.</td></tr>
<tr><td><code>UI_SetSkin</code>                                </td><td>Console command         </td><td>Sets a new skin</td></tr>
<tr><td><code>ui_ShieldBarColor</code>                         </td><td>Console command         </td><td>The color of the secondary Shield bar</td></tr>
<tr><td><code>UI_ShowControlUnderMouse</code>                  </td><td>Console boolean variable</td><td>Highlights the control currently under the mouse</td></tr>
<tr><td><code>UI_ShowRenameDialog</code>                       </td><td>Console command         </td><td>Display the rename unit dialog during a game</td></tr>
<tr><td><code>ui_StrategicIconBlinkDuration</code>             </td><td>Console float variable  </td><td>How long to blink icon when unit is damage</td></tr>
<tr><td><code>ui_StrategicIconBlinkRate</code>                 </td><td>Console float variable  </td><td>Blink timer scale for strategic icons on damage</td></tr>
<tr><td><code>UI_StrategicProjectileLOD</code>                 </td><td>Console float variable  </td><td>At what LODMetric do we draw projectile pixels on strategic view</td></tr>
<tr><td><code>UI_ToggleGamePanels</code>                       </td><td>Console command         </td><td>Hide/show the UI panels in game, and expands the world view to fill the screen when panels are hidden.</td></tr>
<tr><td><code>UI_TrackUnit</code>                              </td><td>Console command         </td><td>track selected units.</td></tr>
<tr><td><code>ui_WaypointLineScale</code>                      </td><td>Console float variable  </td><td>Scale applied to the calculated waypoint line size</td></tr>
<tr><td><code>ui_WindowedAlwaysShowsCursor</code>              </td><td>Console boolean variable</td><td>Always show cursor in windowed mode, regardless of show/hide</td></tr>
<tr><td><code>WeaponTerrainBlockageTest</code>                 </td><td>Sim boolean variable    </td><td>Toggle on/off wepaon collision tests against terrain blockages</td></tr>
<tr><td><code>WIN_ShowLogDialog</code>                         </td><td>Console command         </td><td>Explicit show/hide log dialog box</td></tr>
<tr><td><code>WIN_ToggleLogDialog</code>                       </td><td>Console command         </td><td>Show/hide log dialog box</td></tr>
<tr><td><code>WLD_AdvanceBeat</code>                           </td><td>Console command         </td><td>Advance the sim one beat.</td></tr>
<tr><td><code>wld_ClientDebugDump</code>                       </td><td>Console command         </td><td>Dump out debug info about the network connections</td></tr>
<tr><td><code>WLD_DecreaseSimRate</code>                       </td><td>Console command         </td><td>Decrease the game speed.</td></tr>
<tr><td><code>WLD_GameSpeed</code>                             </td><td>Console command         </td><td>Set a new game speed</td></tr>
<tr><td><code>WLD_IncreaseSimRate</code>                       </td><td>Console command         </td><td>Increase the game speed.</td></tr>
<tr><td><code>WLD_ResetSimRate</code>                          </td><td>Console command         </td><td>Increase the game speed.</td></tr>
<tr><td><code>WLD_RestartBeat</code>                           </td><td>Console command         </td><td>Restart rendering the current beat.</td></tr>
<tr><td><code>wld_RunWithTheWind</code>                        </td><td>Console command         </td><td>If true, run beats as fast as we can.</td></tr>
<tr><td><code>WLD_SingleStep</code>                            </td><td>Console command         </td><td>Single-step the sim one tick.</td></tr>
<tr><td><code>wld_SkewRateAdjustBase</code>                    </td><td>Console float variable  </td><td>How much to adjust the sim rate based on one beat of skew.</td></tr>
<tr><td><code>wld_SkewRateAdjustMax</code>                     </td><td>Console float variable  </td><td>Max amount to adjust the sim rate due to skew.</td></tr>
<tr><td><code>wnd_DefaultCreateHeight</code>                   </td><td>Console integer variable</td><td>Minimum initial window height</td></tr>
<tr><td><code>wnd_DefaultCreateWidth</code>                    </td><td>Console integer variable</td><td>Minimum initial window width</td></tr>
<tr><td><code>wnd_MinCmdLineHeight</code>                      </td><td>Console integer variable</td><td>Minimum command line height</td></tr>
<tr><td><code>wnd_MinCmdLineWidth</code>                       </td><td>Console integer variable</td><td>Minimum command line width</td></tr>
<tr><td><code>wnd_MinDragHeight</code>                         </td><td>Console integer variable</td><td>Minimum drag-resize height</td></tr>
<tr><td><code>wnd_MinDragWidth</code>                          </td><td>Console integer variable</td><td>Minimum drag-resize width</td></tr>
<tr><td><code>WxInputBox</code>                                </td><td>Console command         </td><td>Text the WWxInputBox dialog.</td></tr>
<tr><td><code>ZeroExtraStorage</code>                          </td><td>Console command         </td><td>Set energy and mass extra storage to 0</td></tr>
<tr><td><s><code>ren_Steering</code></s> <i>inaccessible</i></code>
                                                               </td><td>Console boolean variable</td><td>Render steering</td></tr>
<tr><td><s><code>dbg_Ballistics</code></s> <i>inaccessible</i> </td><td>Console boolean variable</td><td>Debug ballistic trajectories</td></tr>
<tr><td><s><code>dbg_EfxBeam</code></s> <i>inaccessible</i>    </td><td>Console boolean variable</td><td>Debug efx beam sliders</td></tr>
<tr><td><s><code>dbg_Emitter</code></s> <i>inaccessible</i>    </td><td>Console boolean variable</td><td>Unused</td></tr>
<tr><td><s><code>dbg_Trail</code></s> <i>inaccessible</i>      </td><td>Console boolean variable</td><td>Debug efx trails </td></tr>
<tr><td><s><code>dbg_CollisionBeam</code></s> <i>inaccessible</i>
                                                               </td><td>Console boolean variable</td><td>Debug collision beams</td></tr>
<tr><td><s><code>dbg_Projectile</code></s> <i>inaccessible</i> </td><td>Console boolean variable</td><td>Debug projectiles</td></tr>

</table>
Sim commands are not console commands, but they all have a corresponding console command alias of <code>DoSimCommand &lt;sim command&gt;</code>; these have been omitted for brevity.


Note that named parameters to these console commands can be in any order.