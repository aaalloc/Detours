# thx to https://github.com/0xeb/detours-cmake/blob/master/3rdparty/detours_lib/CMakeLists.txt

project(
    'Detours',
    ['cpp', 'c'],
    version: '4.0.1',
    default_options: ['cpp_std=c++11'],
)


detours_source = 'src'
samples_root = 'samples'

cc = meson.get_compiler('cpp')
is_msvc = cc.get_id() == 'msvc'

lib_detours_flags = []
if is_msvc
    lib_detours_flags += ['/W4', '/WX', '/Zi', '/MT', '/Gy', '/Gm-', '/Zl', '/Od']
else
    lib_detours_flags += ['-Wall', '-Wextra', '-g', '-O0']
endif

detours_headers = [
    join_paths(detours_source, 'detours.h'),
    join_paths(detours_source, 'detver.h'),
]

detours_sources = [
    join_paths(detours_source, 'creatwth.cpp'),
    join_paths(detours_source, 'detours.cpp'),
    join_paths(detours_source, 'disasm.cpp'),
    join_paths(detours_source, 'disolarm.cpp'),
    join_paths(detours_source, 'disolarm64.cpp'),
    join_paths(detours_source, 'disolia64.cpp'),
    join_paths(detours_source, 'disolx64.cpp'),
    join_paths(detours_source, 'disolx86.cpp'),
    join_paths(detours_source, 'image.cpp'),
    join_paths(detours_source, 'modules.cpp'),
]

# uimports.cpp is included from creatwth.cpp, matching the CMake HEADER_FILE_ONLY flag
uimports_header_only = files(join_paths(detours_source, 'uimports.cpp'))

libdetours = static_library(
    'detours',
    detours_sources + detours_headers,
    include_directories: include_directories(detours_source),
    cpp_args: lib_detours_flags,
    c_args: lib_detours_flags,
)

detours_dep = declare_dependency(
    link_with: libdetours,
    include_directories: include_directories(detours_source),
)


# withdll executable (built for every compiler, like the CMake file)
withdll_exe = executable(
    'withdll',
    join_paths(samples_root, 'withdll/withdll.cpp'),
    dependencies: detours_dep,
    cpp_args: lib_detours_flags,
    c_args: lib_detours_flags,
)

if is_msvc
    ws2_32_dep = cc.find_library('ws2_32', required: true)
    secur32_dep = cc.find_library('secur32', required: true)

    syelog_dir = include_directories(join_paths(samples_root, 'syelog'))

    syelog_lib = static_library(
        'syelog',
        [
            join_paths(samples_root, 'syelog/syelog.cpp'),
            join_paths(samples_root, 'syelog/syelog.h'),
        ],
        include_directories: syelog_dir,
        cpp_args: lib_detours_flags,
        c_args: lib_detours_flags,
        dependencies: [detours_dep, ws2_32_dep, secur32_dep],
    )

    syelog_dep = declare_dependency(
        link_with: syelog_lib,
        include_directories: syelog_dir,
        dependencies: [detours_dep, ws2_32_dep, secur32_dep],
    )

    syelogd_exe = executable(
        'syelogd',
        [
            join_paths(samples_root, 'syelog/syelogd.cpp'),
            join_paths(samples_root, 'syelog/syelog.h'),
        ],
        dependencies: [detours_dep, syelog_dep],
        cpp_args: lib_detours_flags,
        c_args: lib_detours_flags,
    )

    shared_link_args = ['/EXPORT:DetourFinishHelperProcess,@1,NONAME']

    traceapi_dll = shared_library(
        'traceapi',
        [
            join_paths(samples_root, 'traceapi/trcapi.cpp'),
            join_paths(samples_root, 'traceapi/trcapi.rc'),
        ],
        dependencies: syelog_dep,
        cpp_args: lib_detours_flags,
        c_args: lib_detours_flags,
        link_args: shared_link_args,
    )

    tracessl_dll = shared_library(
        'tracessl',
        [
            join_paths(samples_root, 'tracessl/trcssl.cpp'),
            join_paths(samples_root, 'tracessl/trcssl.rc'),
        ],
        dependencies: syelog_dep,
        cpp_args: lib_detours_flags,
        c_args: lib_detours_flags,
        link_args: shared_link_args,
    )
endif
